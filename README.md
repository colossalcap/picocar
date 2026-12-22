# PicoCar

Firmware for a small self-driving car on a Raspberry Pi Pico W. It follows a line, reads Code 39
barcodes on the track to choose its turns, drives around obstacles, measures humps, stops when it
is lifted, and reports everything live over MQTT. It runs on micro T-Kernel 3.0, a real-time
operating system, and is written in C.

A five-person project for INF2004 Embedded Systems Programming at SIT, 2026.

[Barcode pass](https://youtu.be/GweIDDofwxg) | [Crossing a hump](https://youtu.be/4vyPeXknS8E) | [Going around an object](https://youtu.be/9nU9wnezGOc)

## My part: communications

I owned `app_program/subsystem1` and the laptop tools that go with it.

- **Telemetry over MQTT.** The first version sent JSON. I replaced it with bit-packed binary
  messages, so a state update went from about 145 bytes to 18, and wrote the matching decoder in Python.
- **One layout file.** `tools/layout.csv` describes every packed field, and `tools/gen_layout.py`
  generates the C macros from it.
- **Remote commands.** START, STOP, RESET and SUMMARY from a laptop, checked and rate-limited on
  the car.
- **Live dashboard.** A web page with its own small MQTT client that shows the car's state,
  sensors and faults, and sends commands (`tools/dashboard`).
- **Fixing dropped telemetry.** On a phone hotspot, updates stalled for a second or two. I captured
  the traffic, then turned off Wi-Fi power saving and Nagle's algorithm on the MQTT connection. The
  [measurements](testing/subsystem1/logs/2026-11-03_mqtt_wifi/summary.md) are in the test logs.

I also worked on barcode rereads, lift detection and obstacle handling later in the project.

## How it did on demo day

On 25 November 2026 the car completed a 10.5 m track run in 119 seconds with no faults: it decoded
a barcode twice, passed an obstacle and rejoined the line, and took the junction. All host unit
tests passed. Some things were still open, mainly rejoining the line when an obstacle sits just
after a bend, which failed 5 of 6 times. The [test summary](testing/TEST_SUMMARY_2026-11-25.md)
lists every result, including the failures.

## Run the tests

No car needed, only `gcc`, `make` and Python 3 on Linux or WSL:

```bash
make -C testing/host
```

To build and flash the firmware, follow [docs/BUILD.md](docs/BUILD.md).

## Layout

| Path | What it holds | Owner |
|---|---|---|
| `app_program/subsystem1` | Telemetry, commands, packing | Hanzalah |
| `app_program/subsystem2` | Motors, encoders, odometry, safety | Dylan |
| `app_program/subsystem3` | Line following and barcodes | Lucas |
| `app_program/subsystem4` | IMU, humps, lift detection | Faris |
| `app_program/subsystem5` | Mission control, obstacles, lights and buzzer | Afif |
| `tools/` | Dashboard, decoder, layout generator | |
| `testing/` | Test cases, results and raw logs | |
| `kernel/`, `lib/`, `device/`, `include/` | micro T-Kernel and drivers from the course template | |

[TEAM.md](TEAM.md) has the full split, pin map and interfaces.

This is a snapshot of the finished project with student IDs removed. The team's repository and
commit history are at [BlackberryDealer/INF2004_Project](https://github.com/BlackberryDealer/INF2004_Project).

micro T-Kernel 3.0 is © Ken Sakamura / TRON Forum and distributed under the T-License 2.2. The
Pico W port is derived from the μT-Kernel 3.0 BSP (`tron-forum/mtk3_bsp`).
