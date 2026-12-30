# Build and flash the firmware

This guide takes you from a clean machine to PicoCar running on a Raspberry Pi Pico W.

You need a **Raspberry Pi Pico W**, a USB cable, and macOS, Linux, or Windows with
**WSL (Ubuntu)**. On Windows, run every command below in the WSL Ubuntu terminal.

To run the host tests only, you need none of this: see the [main README](../README.md#run-the-tests).

1. [Install the tools](#1-install-the-tools)
2. [Set the Wi-Fi and broker details](#2-set-the-wi-fi-and-broker-details)
3. [Build](#3-build)
4. [Flash](#4-flash)
5. [Read the console](#5-read-the-console)
6. [Build options](#6-build-options)
7. [Working on the code](#7-working-on-the-code)

## 1. Install the tools

| What | Why |
|---|---|
| `git`, `make`, a host C++ compiler | build the project and its UF2 converter |
| Arm GNU Toolchain (`arm-none-eabi-gcc`) | the compiler for the Pico |
| Pico C SDK | source code of the USB, Wi-Fi and TCP/IP drivers |

The SDK does **not** include the compiler, so you need both.

**Basic tools**

```sh
# macOS
xcode-select --install

# Linux / WSL (Ubuntu)
sudo apt update && sudo apt install -y git make g++
```

**Compiler**

On Linux or WSL, `sudo apt install -y gcc-arm-none-eabi` puts it straight on your `PATH`.
Otherwise, download the **AArch32 bare-metal target (arm-none-eabi)** package from the
[Arm GNU Toolchain page](https://developer.arm.com/downloads/-/arm-gnu-toolchain-downloads),
extract it, and add its `bin` folder to your `PATH`.

**Pico C SDK** (any folder works; this guide uses `~/pico`)

```sh
mkdir -p ~/pico && cd ~/pico
git clone --branch 2.2.0 https://github.com/raspberrypi/pico-sdk.git
cd pico-sdk
git submodule update --init lib/tinyusb lib/cyw43-driver lib/lwip
```

The submodules are the USB, Wi-Fi and TCP/IP drivers, and all three are required. The team
built with SDK 2.2.0 and compiler 13.2.1, and the final demo image with SDK 2.3.0 and
compiler 15.2.1.

**Tell your shell where they are.** Add these lines to `~/.bashrc` (Linux, WSL) or `~/.zshrc`
(macOS), with your own paths. Skip the first one if you installed the compiler with `apt`.

```sh
export PATH="$HOME/tools/arm-gnu-toolchain/bin:$PATH"   # folder that contains arm-none-eabi-gcc
export PICO_SDK_PATH="$HOME/pico/pico-sdk"
```

Open a new terminal and check both:

```sh
arm-none-eabi-gcc --version     # prints a version
ls "$PICO_SDK_PATH"             # lists the SDK files
```

## 2. Set the Wi-Fi and broker details

```sh
cp config/wifi_secrets.example.h config/wifi_secrets.h
```

Edit `config/wifi_secrets.h` with your network name, its password, and the address of the
computer that runs the MQTT broker. Git ignores this file, so your password is never committed.
It **is** compiled into the firmware image, so do not share the `.uf2` either.

If [`car_link.py`](../tools/dashboard/README.md#every-session) is running on the broker's
computer, the car finds the broker by itself and ignores the address in this file.

## 3. Build

This is the build the car ran on demo day: single core, with Wi-Fi and MQTT.

```sh
cd build_make
make SMP=0 NET=lwip MQTT=1 -j8
```

The result is `build_make/mtk3pico_smp0_usb_cdc_wifi_lwip_mqtt.uf2`.

If `make` stops, the message says what is missing:

| Message | Fix |
|---|---|
| `arm-none-eabi-gcc not found` | Add the compiler's `bin` folder to `PATH` |
| `PICO_SDK_PATH is not set` | Set `PICO_SDK_PATH` |
| `... not found below ...; initialize the pico-sdk submodules` | Run the `git submodule` command in step 1 |

## 4. Flash

1. Hold **BOOTSEL** while you plug the Pico W into USB, then release it. A drive called
   **RPI-RP2** appears.
2. Copy the `.uf2` file onto that drive. In WSL, `explorer.exe .` opens the current folder in
   Windows. The Pico reboots by itself.

## 5. Read the console

Open the Pico's USB serial port at 115200 baud:

```sh
screen /dev/tty.usbmodem* 115200      # macOS (quit: Ctrl-A, then K)
screen /dev/ttyACM0 115200            # Linux
```

On Windows, use PuTTY or the VS Code *Serial Monitor* on the new COM port. The first line is
`=== CSC28 PicoCar on micro T-Kernel ...`, followed by `single-core build`.

To see live telemetry and send commands, set up the [dashboard](../tools/dashboard/README.md).

## 6. Build options

Options go after `make`, in any order. They are not remembered, so give them every time.
Switching options needs no `make clean`: the makefile notices and recompiles.

| Option | Values (**default**) | What it does | Added to the image name |
|---|---|---|---|
| `SMP` | `0`, **`1`** | `0` runs on one core, as the car does; `1` uses both cores | `_smp0`, `_smp1` |
| `NET` | **`none`**, `lwip` | `lwip` adds TCP/IP. Needs `config/wifi_secrets.h` | `_lwip` |
| `MQTT` | **`0`**, `1` | `1` adds telemetry and remote commands. Needs `NET=lwip` | `_mqtt` |
| `DEBUG_MQTT` | **`0`**, `1` | `1` also publishes console lines and raw sensor readings. Needs `MQTT=1` | `_dbg` |
| `TEST` | **`0`**, `1` | `1` runs the on-target self-tests at power-up | `_test` |
| `PROBE` | **`0`**, `1` | `1` drives the timing probe on GP14 for an oscilloscope | `_probe` |

For example, the test image for the car:

```sh
make SMP=0 NET=lwip MQTT=1 TEST=1 -j8
# -> mtk3pico_smp0_usb_cdc_wifi_lwip_mqtt_test.uf2
```

**Template options this project cannot use.** The course template also has `WIFI=none`,
`CONSOLE=uart` and `CRASH_REPORT=1`. The build stops with an error if you try them: the
drivers need the Wi-Fi build, and the other two take GP0 and GP1, which belong to the
ultrasonic sensor.

The options are defined in [`build_make/pico_rp2040.mk`](../build_make/pico_rp2040.mk). Kernel
limits, such as the number of tasks, are in [`config/config.h`](../config/config.h).

## 7. Working on the code

- The program starts in `usermain()` in [`app_program/app_main.c`](../app_program/app_main.c).
  It creates every kernel object, then starts every task.
- Every `.c` file in `app_program/` and its subfolders is compiled automatically.
- Drivers are `drv_<name>.c` and `drv_<name>.h` in the folder of the subsystem that owns the
  hardware.
- [TEAM.md](../TEAM.md) lists the pins, peripherals, task priorities and interfaces. Check it
  before you use a pin.
- After you change `tools/layout.csv`, run `make layout` in `build_make/` to regenerate the
  packed-data macros.
- Before you commit, run `make -C testing/host` and `tools/barr_check.sh`.

---

micro T-Kernel 3.0 © Ken Sakamura / TRON Forum, distributed under the T-License 2.2. The
dual-core RP2040 port is derived from the official μT-Kernel 3.0 BSP (`tron-forum/mtk3_bsp`,
branch `pico_rp2040`).
