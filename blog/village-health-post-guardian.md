---
publishDate: 2027-01-10T00:00:00Z

title: Village Health Post Guardian

excerpt: A low-cost MYOSA monitor that watches vaccine and medicine storage at rural health posts and raises an alert when storage conditions go wrong.

image: village-health-post-guardian/cover.jpg

tags:
  - healthcare
  - cold-chain
  - esp32
  - iot
  - myosa
---

> Keeping village vaccines safe with a sensor box that never sleeps.

---

## Acknowledgements

We thank our faculty mentor, Dr. Anju Pradeep, the Department of Electronics, Cochin University of Science and Technology (CUSAT), and Team MYOSA Sensors and the IEEE Sensors Council for the MYOSA platform.

**Team:** Ivana Anto Kallookaran (Team Lead), Neeraj Subhash

---

## Overview

<!-- TODO: 1 paragraph each. Answer the 4 questions the judges check for. -->

**What it does:** TODO

**What problem it solves:** TODO (vaccines and some medicines spoil if storage goes out of the safe temperature range, and small rural health posts often have no way to know when this happens)

**Who it is for:** TODO (health post staff, ASHA / ANM workers, district health officers)

**How it works (short):** TODO

**Key features:**

* TODO – storage temperature monitoring (BMP180)
* TODO – door-open / light-exposure detection (APDS9960)
* TODO – movement / tamper detection (MPU6050)
* TODO – alerts (buzzer / LED / phone / dashboard)

---

## Demo / Examples

### Images

<p align="center">
  <img src="/assets/images/village-health-post-guardian/cover.jpg" width="800"><br/>
  <i>TODO caption – the finished unit</i>
</p>

<p align="center">
  <img src="/assets/images/village-health-post-guardian/block-diagram.png" width="800"><br/>
  <i>TODO caption – system block diagram</i>
</p>

<p align="center">
  <img src="/assets/images/village-health-post-guardian/installed-unit.jpg" width="800"><br/>
  <i>TODO caption – unit installed in a storage box / fridge</i>
</p>

### Videos

<video controls width="100%">
  <source src="/village-health-post-guardian-demo.mp4" type="video/mp4">
</video>

---

## Features (Detailed)

### 1. Storage temperature monitoring

TODO – sensor used, how often it reads, the safe range you chose and why, what happens when it goes out of range.

### 2. Door-open and light-exposure detection

TODO – how the APDS9960 detects the box/fridge being opened, how long it can stay open before an alert.

### 3. Movement and tamper detection

TODO – how the MPU6050 detects the box being moved, dropped or tampered with.

### 4. Alerts and logging

TODO – local alerts (buzzer/LED/OLED), remote alerts, and what is logged.

---

## Usage Instructions

TODO – step by step: power on, place the unit, what the LEDs/screen mean, what to do on an alert.

```plaintext
TODO – e.g. how to flash the firmware or open the dashboard
```

---

## Tech Stack

* **Hardware:** MYOSA kit (ESP32 board, BMP180, APDS9960, MPU6050), TODO
* **Firmware:** Arduino C++ (ESP32 core), TODO libraries
* **Connectivity / Dashboard:** TODO
* **Tools:** Arduino IDE / PlatformIO, TODO

---

## Requirements / Installation

```bash
# TODO – e.g. arduino-cli commands or list of Arduino libraries to install
```

---

## File Structure (Optional)

```
/village-health-post-guardian
  ├─ village-health-post-guardian.md
  ├─ village-health-post-guardian-demo.mp4
  ├─ cover.jpg
  ├─ block-diagram.png
  ├─ installed-unit.jpg
  └─ firmware/
      └─ guardian.ino
```

---

## License (Optional)

MIT License

---

## Contribution Notes (Optional)

TODO
