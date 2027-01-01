# Skylla – Robot Arm

Small computer next to the robot arm on my desk. It moves the arm and reads its
cameras.

| | |
|---|---|
| Hardware | Raspberry Pi 5, 4 GB, active cooler |
| System | Raspberry Pi OS Lite, 64-bit |
| Arm | SO-101 with six bus servos, 12 V, connected by USB |
| Cameras | USB camera on the wrist, Camera Module 3 Wide above the desk |

## Role

| Service | Purpose |
|---|---|
| [Skylla](https://github.com/NoahRolli/skylla) | Control panel: follow, search, hold, park, voice commands |

It is the only program that talks to the arm. Heavy work runs elsewhere: Argos
on Thoth recognises faces and objects, Whisper on Thoth understands speech.
Daedalus receives the joint angles and shows the arm in the 3D apartment.

## Setup, in short

1. Install Raspberry Pi OS Lite and allow SSH by key only.
2. Give it a fixed address in the main network.
3. Run the setup script of the Skylla repository and copy the calibration of the arm.
4. Set the password and install the background service.
5. Add Skylla to Caddy. The Pi accepts requests from Caddy only.

## Good to know

- The arm has its own 12 V supply. Without power it drops, so park it first.
- Shut the Pi down and unplug it before touching the camera cable.
- Cameras and image recognition sleep while nobody uses the arm.
