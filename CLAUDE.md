# Cat Feeder

A Raspberry Pi–driven cat feeder. A small motor turns a cereal dispenser so food drops into a bowl. A camera points at the bowl so you can see whether it is empty or full.

The whole thing is controlled from a web page served by the Pi:
- A **Feed** button that runs the motor for one portion.
- A **live camera stream** of the bowl.

## Hardware

Claude cannot see the hardware, so guesses here become bugs. Ask instead of assuming.

- **Board:** Raspberry Pi 3 Model B v1.2 (1 GB RAM, quad-core 1.2 GHz). Keep things light: modest stream resolution/framerate, no heavy dependencies.
- **OS:** not installed yet. Plan: **Raspberry Pi OS Lite (64-bit)**, latest release, flashed with Raspberry Pi Imager with SSH and Wi-Fi enabled. Lite = no desktop, which saves RAM on the 1 GB Pi 3. The Pi is headless: all setup happens over SSH. Update this line with the actual version once installed (`cat /etc/os-release`).
- **Camera:** Pi Camera via the CSI ribbon connector, accessed with `picamera2`.
- **Motor (current): servo motor**, used for prototyping.
  - Wired to **physical pins 4, 11 and 14**: pin 4 = 5V, pin 14 = GND, pin 11 = signal = **BCM GPIO17**. `gpiozero` uses BCM numbers, so the code uses `17`.
  - A standard servo only turns about 180° and cannot spin a full revolution.
- **Motor (planned): stepper motor**, which can turn full revolutions. Not bought yet, so the model, driver, pins and steps per revolution are unknown.
- **One portion =** not decided yet; it depends on the final motor and dispenser. Keep it as one config value, not hard-coded in several places.

Because the motor will change, `app/motor.py` hides it behind one interface (`feed(portions=1)`) with one implementation per motor type (`ServoMotor`, later `StepperMotor`, plus `MockMotor`). The motor type, pins and portion size come from config (`app/config.py`), so switching to the stepper is a config change plus one new class.

## Architecture

<!-- Proposed defaults; change if you prefer something else. -->
- **Backend:** Python 3 + Flask (`app/`), served on port 8000 on the local network.
- **Motor control:** `gpiozero` in `app/motor.py`. Exposes a single `feed(portions=1)` function.
- **Camera:** `picamera2` in `app/camera.py`, streamed to the browser as MJPEG on `/stream`.
- **Frontend:** one plain HTML page (`app/templates/index.html`) with vanilla JS — no build step.
- **Endpoints:**
  - `GET /` – the page
  - `GET /stream` – MJPEG camera stream
  - `POST /feed` – run the motor for one portion, returns JSON status

## Development

Code is written on a Mac and run on the Pi. The Mac has no GPIO or Pi camera, so:
- Hardware access goes through `app/motor.py` and `app/camera.py` only.
- When `CATFEEDER_MOCK=1` (or the hardware libraries are missing) use fake implementations: the motor logs instead of turning, the camera serves a static/test image. The app must start and be fully clickable on the Mac in mock mode.

Commands:
```bash
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
CATFEEDER_MOCK=1 flask --app app run --port 8000   # on the Mac
pytest                                             # tests run in mock mode
```

## Running on the Pi

The repo is cloned on the Pi and the app is started from there:
```bash
sudo apt install python3-picamera2        # once; picamera2 comes from apt, not pip
git clone <repo-url> ~/cat-feeder && cd ~/cat-feeder
python3 -m venv --system-site-packages .venv && source .venv/bin/activate
pip install -r requirements.txt
flask --app app run --host 0.0.0.0 --port 8000
```
To update: `git pull` and restart the app. The venv needs `--system-site-packages` so it can see the apt-installed `picamera2`. Then open `http://<pi-ip>:8000` from a device on the same network.

## Rules

- **Motor safety:** the motor must never run unbounded. Every run has a hard maximum duration/step count, and the coils are released (or the motor stopped) when it finishes or on error.
- **One feed at a time:** `/feed` takes a lock; a second press while feeding returns "busy" instead of queuing another run.
- Only one process may own the camera; share a single camera instance across all stream clients.
- No authentication — the page is only reachable on the home network. Do not expose it to the internet.
- Keep dependencies minimal; it has to install cleanly on a Pi.
- Don't change GPIO pin numbers or portion size without asking — they match physical wiring.
