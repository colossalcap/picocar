# PicoCar

[![Tests](https://github.com/colossalcap/picocar/actions/workflows/tests.yml/badge.svg)](https://github.com/colossalcap/picocar/actions/workflows/tests.yml)

Real-time firmware for a small self-driving car, written in C for the Raspberry Pi Pico W. The
car follows a line, reads barcodes on the track to decide where to turn, drives around
obstacles, and streams its state to a live web dashboard.

Built by a team of five for INF2004 Embedded Systems Programming at the Singapore Institute of
Technology (SIT), 2026.

**Watch it run:** [reading a barcode](https://youtu.be/GweIDDofwxg) ·
[crossing a hump](https://youtu.be/4vyPeXknS8E) ·
[going around an object](https://youtu.be/9nU9wnezGOc)

## What it does

- **Follows a line** with two infrared sensors and closed-loop control of each wheel's speed.
- **Reads Code 39 barcodes** as it drives over them, and maps each one to left, right, straight
  or U-turn.
- **Avoids obstacles**: it stops, scans with an ultrasonic sensor on a servo, picks a side,
  drives around and rejoins the line.
- **Senses the ground** with an accelerometer: it measures humps and stops when it is lifted.
- **Fails safely**: the motors brake on a stall or sensor fault, and a watchdog resets the car
  if a critical task stops responding.
- **Reports live over Wi-Fi**: state five times a second, plus events and faults. It also
  accepts remote start, stop and reset.

## How it works

The firmware runs on micro T-Kernel 3.0, a real-time operating system. Seven tasks share the
work, and each piece of hardware belongs to exactly one task.

```mermaid
flowchart LR
    subgraph car["Car: Raspberry Pi Pico W"]
        line["Line following"] --> motion["Motion control"]
        barcode["Barcode reader"] --> mission["Mission control"]
        imu["IMU: humps and lift"] --> mission
        obstacle["Obstacle scanner"] --> mission
        mission --> motion
        mission --> telemetry["Telemetry"]
    end
    subgraph laptop["Laptop"]
        broker["MQTT broker"] <--> dashboard["Web dashboard"]
    end
    telemetry -- "state, events" --> broker
    broker -- "commands" --> mission
```

The line, motion and IMU tasks run every 10 ms. The telemetry task has the lowest priority, so
reporting never delays driving. [TEAM.md](TEAM.md) documents every task, pin and interface.

## My contribution: communications

I'm Hanzalah, and I owned [`app_program/subsystem1`](app_program/subsystem1) and the laptop
tools that go with it.

| Problem | What I did | Result |
|---|---|---|
| JSON telemetry was large | Designed a bit-packed binary format, with a matching decoder in Python | A state update shrank from 145 bytes to 18 |
| Updates stalled on a phone hotspot | Captured the traffic, then turned off Wi-Fi power saving and Nagle's algorithm | Longest gap in a two-minute capture fell from 1.7 s to 0.3 s |
| Firmware and tools could disagree on the format | Described every field in one file, [`tools/layout.csv`](tools/layout.csv), and generated the C macros and Python tables from it | One source of truth, checked by the tests |
| The car was hard to observe and control on the track | Built a [web dashboard](tools/dashboard) with its own small MQTT client, plus validated and rate-limited remote commands | Live state, sensors, faults and control from a browser |

The numbers come from the [message size](docs/message_sizes.md) and
[Wi-Fi](testing/subsystem1/logs/2026-11-03_mqtt_wifi/summary.md) measurements. Later in the
project I also worked on barcode rereads, lift detection and obstacle handling.

## Results on demo day

On 25 November 2026 the car completed a 10.5 m run in 119 seconds with no faults. It decoded a
barcode twice, passed an obstacle, rejoined the line and took the junction.

Some issues were still open when the project ended:

- When an obstacle sat just after a bend, the car failed to rejoin the line in 5 of 6 runs.
- The on-target test image reset partway through its self-tests.
- Hump heights were logged but never checked against a ruler.

The [test summary](testing/TEST_SUMMARY_2026-11-25.md) lists every result, including the
failures.

## Run the tests

The control logic, message formats and simulations run on a computer, with no car needed. On
Linux or WSL with `gcc`, `make` and Python 3:

```bash
git clone https://github.com/colossalcap/picocar.git
cd picocar
make -C testing/host
```

This runs more than 900 checks. Install Node.js as well to include the dashboard's JavaScript
checks. The same tests run on GitHub on every push.

## Run the car

Follow the [build guide](docs/BUILD.md) to compile the firmware and flash it to a Pico W, then
the [dashboard guide](tools/dashboard/README.md) to connect to it. The dashboard also works
[without the car](tools/dashboard/README.md#without-the-car), using a simulated one.

## Repository layout

| Path | Contents | Owner |
|---|---|---|
| [`app_program/subsystem1`](app_program/subsystem1) | Telemetry and remote commands | Hanzalah |
| [`app_program/subsystem2`](app_program/subsystem2) | Motors, encoders, odometry, safety | Dylan |
| [`app_program/subsystem3`](app_program/subsystem3) | Line following and barcodes | Lucas |
| [`app_program/subsystem4`](app_program/subsystem4) | IMU, humps, lift detection | Faris |
| [`app_program/subsystem5`](app_program/subsystem5) | Mission control, obstacles, lights and buzzer | Afif |
| [`tools/`](tools) | Dashboard, message decoder, layout generator | |
| [`testing/`](testing) | Test cases, results and raw logs | |
| [`docs/`](docs) | Build guide, data formats, memory use, coding standard | |
| `kernel/`, `lib/`, `device/`, `include/` | micro T-Kernel and drivers from the course template | |

## Credits

This is a snapshot of the finished project with student IDs removed. The team's repository and
full commit history are at
[BlackberryDealer/INF2004_Project](https://github.com/BlackberryDealer/INF2004_Project).

micro T-Kernel 3.0 is © Ken Sakamura / TRON Forum and distributed under the T-License 2.2. The
Pico W port is derived from the μT-Kernel 3.0 BSP (`tron-forum/mtk3_bsp`).
