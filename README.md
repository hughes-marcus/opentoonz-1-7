<h1 align="center">Opentoonz 1 7 - Open Source 2D Animation Studio on Windows 10/11</h1>

<p align="center"><i>Opentoonz is a free 2D animation production suite developed by DWANGO and maintained as open source, originally derived from Toonz software used in professional studios. Independent animators, students, and small studios use it to draw, sequence, and render frame-by-frame animation without paying subscription fees. It sits on the desktop as your primary animation workstation, complementing tools like a tablet driver, an image editor, or a video compositor.</i></p>

<p align="center"><img src="https://img.shields.io/badge/Status-Working-2ea44f?style=flat&labelColor=161b22" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0a65c2?style=flat&logo=windows&logoColor=white&labelColor=161b22" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-8957e5?style=flat&labelColor=161b22" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-2b8a3e?style=flat&labelColor=161b22" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026-7e57c2?style=flat&labelColor=161b22" alt="Version 2026"></p>

<p align="center"><img src="./assets/cover.png" alt="Opentoonz 1 7 on Windows, reference page banner" width="100%"></p>

<p align="center">
  <a href="https://hughes-marcus.github.io/opentoonz-1-7/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Opentoonz 1 7

Opentoonz is a 2D animation production suite maintained by the DWANGO Opentoonz project, released as free open source software. It combines raster and vector drawing tools with a frame-by-frame timeline, onion skinning, and a camera capture workflow in one application, whereas many competing animation tools split drawing and sequence editing across separate programs or lock key features behind subscriptions.

The program was built for hand-drawn style shorts and episodic work, so it reads and writes layered raster images, vectors, and standard image sequence formats rather than proprietary project containers. On Windows it installs as a standalone desktop application and expects a graphics tablet for comfortable drawing; it lives alongside your image editor, audio tool, and video compositor rather than replacing them, and exports finished frames or movies for the next step in your pipeline.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 (64-bit) | Windows 10/11 (64-bit, latest updates) |
| CPU | Dual-core 2 GHz | Quad-core 3 GHz or faster |
| RAM | 4 GB | 8 GB or more |
| GPU | OpenGL 2.0 capable | Dedicated GPU with 2 GB VRAM |
| Storage | 2 GB free space | SSD with 20 GB free for projects and caches |
| Tablet | Mouse works but is slow | Pressure-sensitive pen tablet with current drivers |

## What It Does

* Draws raster and vector strokes on a per-frame or per-level basis with pressure sensitivity.
* Sequences drawings on a timeline using frame-by-frame exposure and cel reuse.
* Previews adjacent frames through onion skinning so you can align motion between drawings.
* Captures frames from a connected camera or scanner for stop-motion and paper-based work.
* Composites layers, applies effects, and renders the result to image sequences or movie files.
* Manages columns, levels, and scenes in a project structure that survives across sessions.
* Exports and imports standard image formats so frames can round-trip through other editors.

## Why It's Useful

If you draw animation by hand you eventually face the problem of keeping hundreds or thousands of drawings organized and in order. Opentoonz gives each drawing a place in a timeline and a level, so you can scrub, duplicate, and reuse cels without renaming files in Explorer and hoping nothing drifts out of sync.

Onion skinning matters more than it sounds. Seeing the previous and next drawing faintly behind the current one is how you judge spacing and timing, and doing that manually with two image viewer windows is tedious and error-prone. Opentoonz puts it in the canvas with adjustable range and opacity.

Stop-motion and paper workflows are a common case where people get stuck: a camera or scanner produces a frame, but getting those frames into a timeline with consistent numbering usually means scripting or manual renaming. Opentoonz captures directly into the scene, so the frame lands where it belongs. And because the program is free and open source, students and hobbyists can work in the same tool that studio shorts use without committing to a license.

## Getting Started

1. Download the Opentoonz 1 7 installer for Windows from the official release page and run it, accepting the default install location.
2. Launch Opentoonz from the Start menu and, on first run, choose a projects folder on a drive with plenty of free space.
3. Open the Preferences dialog and confirm the drawing tablet is detected and pressure sensitivity is enabled.
4. Create a new scene with File > New Scene, pick a resolution, and set the frame count to something short like 24 frames.
5. Draw a stroke on frame 1, advance to frame 2, and draw a slightly moved stroke to confirm onion skinning is visible.
6. Press play in the viewer to check the two frames animate, then save the scene.

## Common Tasks

**Draw a short animation cycle.** Create a new scene, draw your key poses on separate frames, then use the timeline to add in-betweens. Onion skinning shows neighboring frames while you draw so spacing stays consistent.

**Capture frames from a camera.** Open the Camera Capture window, select your connected camera, and press the capture button for each frame. Captured frames land in the current scene in order without manual file handling.

**Render a scene to video.** Open the Output Settings, choose your resolution and frame range, set the file format to a movie container, and start the render. The progress dialog shows each frame as it is written.

**Import existing drawings.** Use File > Import to bring image sequences into a level, then drag the level onto the timeline. This is how you bring in artwork scanned or drawn in another application.

## FAQ

### Does Opentoonz 1 7 support pressure-sensitive drawing tablets?

Yes. Opentoonz reads pressure from tablets that expose it through the Windows driver, which affects stroke width and opacity in the drawing tools. Check that the tablet driver is installed before launching the program.

### Can I work with vector and raster drawings in the same scene?

Yes. Opentoonz supports both raster levels and vector levels, and a single scene can contain both kinds of columns. Vector strokes stay editable as paths, while raster strokes are painted pixels.

### Where does Opentoonz store my scenes and levels?

Scenes and levels are stored as files inside the projects folder you chose during setup, organized by project name. You can change the projects location later in Preferences if you move to a larger drive.

### Does the camera capture feature require a specific camera model?

Opentoonz uses the standard Windows camera interface, so most webcams and capture devices that appear in Windows work. For dedicated animation cameras, confirm the device is recognized by Windows first.

## Notes

Opentoonz is open source software developed and distributed by the DWANGO Opentoonz project. Windows is a trademark of Microsoft Corporation. Tablet and camera brand names belong to their respective owners.