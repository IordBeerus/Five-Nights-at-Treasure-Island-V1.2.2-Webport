# Five Nights at Treasure Island — v1.2.2 Web Port

A browser port of **Five Nights at Treasure Island v1.2.2** (v1.2.2-a, January 2021, Radiance Team), exported from Clickteam Fusion 2.5 to HTML5.
It runs in a current web browser. No install is needed.

This repository holds only the files that make the game run. The game itself was made by Radiance Team (original by AnArt1996).

**Play online:** <https://iordbeerus.github.io/Five-Nights-at-Treasure-Island-V1.2.2-Webport/>

![Main menu](screenshots/main-menu.png)

## Play

### Offline: one file, no server

Download **[FNaTI-offline.html](https://github.com/IordBeerus/Five-Nights-at-Treasure-Island-V1.2.2-Webport/releases/download/v1.2.2-offline/FNaTI-offline.html)** (298 MB) from the [Releases page](https://github.com/IordBeerus/Five-Nights-at-Treasure-Island-V1.2.2-Webport/releases/tag/v1.2.2-offline) and double-click it. The whole game is inside that one file. It needs no web server, no internet and no other files.

Click the loading screen to switch to full screen.

### Online: from this repository

The files in this repository must be served over HTTP. Browsers block local file loading from `file://`.

**Run it on your PC:**

1. Download or clone this repository.
2. Open a terminal in the folder.
3. Start a local web server, for example:

   ```
   python -m http.server 8000
   ```

4. Open <http://localhost:8000> in your browser.

**Play online (GitHub Pages):** <https://iordbeerus.github.io/Five-Nights-at-Treasure-Island-V1.2.2-Webport/> (this repository, branch `main`, root folder).

The loading screen fills the window and shows the real load progress. Click the loading screen to switch to full screen (or press F11). The game keeps the 16:9 shape and scales to fit the window.

Tested in Microsoft Edge (Chromium engine). It should also work in current Chrome, Firefox and Safari.

## Controls

| Input | Action |
|---|---|
| **Mouse** | Click the menu buttons and the camera buttons (CAM 1–10) on the map. |
| **Move the mouse to the bar at the bottom of the screen** | Raise the camera monitor. Move to the bar again to lower it. |
| **SPACE** | Shut off the camera you are watching. The screen shows "CAM OUT OF ORDER" and the noise lures a suit out of your office. The camera comes back after about 30 seconds. |
| **SHIFT** | Turn the office lights off or on. Lights off saves power, but do not stay in the dark too long. |
| **Hold CTRL** | Stand still. |
| **S** | Skip the phone call. |

These hints are shown on the screen at the start of Night 1.

## Goal

You work the night shift as an intern at the old **Treasure Island** attraction. Your goal is to **survive each night from 12 AM to 6 AM**.

- You have **10 security cameras** on the monitor. The suits (the animatronics) move around the building at night.
- If a suit enters your office, **open the monitor and press SPACE** to shut off a camera. The loud noise pulls the suit back to its room. If you are too slow, the suit kills you and the night starts again.
- The monitor and the office lights use **power** (shown at the bottom left: `Power: 99%`). Power drops while you use them. One tip screen says: *"Turning off the office lights can save power. Be very careful with the switch, and don't stay in the dark."*

## Screenshots

| | |
|---|---|
| ![Loading screen](screenshots/loading-screen.png) Loading screen | ![Main menu](screenshots/main-menu.png) Main menu |
| ![Night 1 office](screenshots/night-1-office.png) Night 1 — the office | ![Camera monitor, CAM 10](screenshots/monitor-cam-10.png) Camera monitor — CAM 10 |
| ![Camera monitor, CAM 4](screenshots/monitor-cam-4.png) Camera monitor — CAM 4 | ![Camera monitor, CAM 2](screenshots/monitor-cam-2.png) Camera monitor — CAM 2 |

## What is in this repository

- `index.html` – the page: custom loading screen, full-screen click, start of the game.
- `src/Runtime.js` – the Clickteam Fusion HTML5 runtime, with small patches so the images load and the game fits the window.
- `resources/` – the game data (`fnati.cch`, `fnati.cc1`–`cc3`), the sounds (MP3, plus `0020.ogg`) and the images.
- `loader/logo.png` – the logo on the loading screen.
- `screenshots/` – the pictures in this README.

Notes:

- The offline single file, `FNaTI-offline.html` (298 MB), is in [Releases](https://github.com/IordBeerus/Five-Nights-at-Treasure-Island-V1.2.2-Webport/releases/tag/v1.2.2-offline): it is bigger than GitHub's 100 MB file limit, so it is not in the repository files.
- The images are WebP copies of the original PNG files (579 MB as PNG, about 90 MB as WebP).
- The exported `0020.mp3` is broken. The runtime falls back to `0020.ogg` for that sound.
