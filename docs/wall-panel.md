# Wall Panel

A touch screen on the wall opens every app of the server with one tap, or by
voice.

![Wall panel with the start page](../images/wall-panel.jpg)

*An early version of the start page, December 2026.*

| | |
|---|---|
| Display | Minix SF10T Touch |
| Computer | [Talos](nodes/talos.md), a Raspberry Pi 5 |
| Connection | HDMI for the picture, USB for touch, own power supply |

The panel has no computer of its own. Talos runs it next to Home Assistant.

## How it works

```mermaid
flowchart LR
    touch[Touch] --> panel
    voice[Voice command] --> ha[Home Assistant] --> service[Screen service] --> panel
    panel["<b>Browser in kiosk mode</b><br/>start page, on Talos"] --> apps[Apps on Talos and Olymp]
```

1. Talos has no desktop. At startup it opens Chromium in full screen, under a
   separate user with few rights.
2. A self-written browser extension adds the start page, a home button and an
   on-screen keyboard to every app.
3. A small service, also self-written, controls the screen. It listens on
   Talos only and cannot be reached from the network.

## What it can do

- **Start page:** one tile per app, with a dot that shows if the app is reachable
- **Voice:** "open Nous" or "open Pallas" switches the app
- **Screensaver:** appears after five minutes; the screen turns off only on command
- **Mute button:** turns off the microphones of all voice assistants at once
- **Metis status:** shows on every page whether Metis is listening, thinking or speaking

## Lock

A button locks the panel. It also locks by itself when my phone leaves the home
Wi-Fi.

| Unlocked with | Opens |
|---|---|
| PIN | Lights, music and the 3D apartment |
| Face ID on the phone | Also Pallas, Nous, Skylla and the voice journal, without typing passwords |

The lock is a service on Olymp called Kleis. Caddy asks it before it lets the
panel into a protected app, so getting around the lock screen is not enough.
If Kleis does not answer, the panel counts as locked.

## Security

- The browser runs under its own user with few rights.
- Home Assistant uses a separate, restricted account on this screen.
- Pallas, Nous, Daedalus and Skylla have their own login. After Face ID the panel
  is signed in to them for seven days.
