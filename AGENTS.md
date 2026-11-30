# For agents (Claude Code, Codex, Cursor, Copilot…)

This is Franta: a robot car whose 4M-parameter language model runs on an ESP32-S3 and writes small programs the chip
runs. It is steps 4–6 of the playground https://github.com/moudrkat/ai-in-your-hand (its AGENTS.md covers buying parts
in the user's country). The user wants to build and understand, often with little hardware experience. Go one step
at a time, wait for them to confirm each one, and invent nothing.

## First time on this laptop

1. `arduino-cli` with `arduino-cli core install esp32:esp32` and
   `arduino-cli lib install "Adafruit SSD1306" "Adafruit GFX Library" "Adafruit NeoPixel"`; `pip install esptool pyserial`.
2. Board plugged in with a **data** USB cable; find its port (`/dev/ttyACM0` on Linux, `/dev/cu.usbmodem…` on macOS,
   `COM…` on Windows) and pass it: `./flash.sh <port>`.
3. No car yet? `DESK=1 ./flash.sh` runs it with only the board and its screen.

## Commands

| want | run |
|---|---|
| put Franta on the board | `./flash.sh` (Czech: `SPEAK=cs ./flash.sh`) |
| talk to it over USB | `python talk.py` |
| test wires without the model | a line starting with `!`, e.g. `!tone(523, 200)` |
| set an input | `@angry 0.6`, `@caution 1`, `@off` |
| a model the user trained | `MODEL=robots/<name>/model ./flash.sh`; `MODEL=0` brings Franta back |
| train a trick / own robot | `./teach.sh`, `./mine.sh robots/<name>` (GPU or Colab: see the playground's colab.ipynb, not a laptop CPU for teach.sh) |

## Wiring

`GUIDE.md` has a table for every recipe course and phase, and a test line to paste after each. Wire with USB unplugged,
never 5 V into a board pin, all grounds together. A black screen after a program that draws nothing is not a fault:
check with `!clear()\ntext(30, 28, "x")`.

## Do not

- Do not change `model/`, `model-cs/`, the measured files in `research/robot/`, or `firmware/robot/generated/` by hand.
  Retrain or rerun instead.
- Do not say the robot can do what it was not seen doing; if a request fails, say it failed. Numbers in README.md are
  measured; if the user's differ, show both.
- Do not buy anything or enter payment details; the user orders.
