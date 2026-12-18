# Pi 4 Mecanum Rover

**Status:** In progress · **Category:** Robotics

Cokoino 4WD mecanum rover with pan/tilt camera, driven by gamepad.

## Hardware
- Raspberry Pi 4
- Cokoino CK0018 DRV8833 4WD HAT
- Mecanum wheels
- Pan/tilt servos
- 4S LiPo (see robot-power-distribution)

## Software
- Python gamepad control

## Features
- Left stick forward/back, right stick strafe

## Code
Source runs on: **Pi 4 rover**. Push updates from that machine with [`sync-to-github.sh`](https://github.com/sagescolorado/sagescolorado.github.io/blob/main/tools/sync-to-github.sh):

```bash
./sync-to-github.sh pi4-mecanum-rover /path/to/project
```

## Secrets
Wi-Fi, MQTT, API keys and tokens live in a git-ignored `.env` (see `.env.example`) — never in committed code.

---
Part of the [Sages Colorado project portfolio](https://sagescolorado.github.io/).
