# 5. Screen Recording

[← Categories](04-categories.md) · [Contents](README.md) · [Next: Video Editor →](06-video-editor.md)

Records the screen as **MP4** (with sound and microphone narration) or **GIF** (no sound). You can draw on the screen and zoom while recording, and your clicks are logged for automatic zoom and step manuals later.

## 5.1 Recording step by step

![After picking the recording area — the recording bar](../images/en/r-scene.png)

1. **Start**: `Shift+F9` · **Recording** on the quick bar · **Tray › Screen recording (MP4 / GIF)** · or pick a region while capturing and press `R`.
2. **Pick the area**: drag a region, or click a window (records that window).
3. Check format, sound, webcam and options on the **recording bar** (5.2).
4. **● Start Recording** (or `Shift+F9`) → after a countdown (3 s by default) recording starts.
5. **■ Stop** or `Shift+F9` → "Saving…" → a notice when it is saved, and the **video editor** opens (MP4; can be turned off).

- Pause / resume: `Ctrl+Alt+F9`
- The recording is saved in the save folder, copied to the clipboard (paste to share) and shows up in the editor's capture list at once.
- Quitting while it is being saved still saves the whole video.

## 5.2 The recording bar

### Before recording

![Recording bar before recording](../images/en/r-bar-setup.png)

| Item | Description |
|---|---|
| **MP4 / GIF** | Format. GIF has no sound |
| **Cursor** | Include the mouse cursor |
| **Follow window** | When a window was picked: records only that window, even if it is moved or covered. Off: records that area of the screen |
| **Mic** | Microphone narration; ▾ for the device and its volume |
| **System audio** | Sound played on the PC (videos, notification sounds); ▾ for the volume |
| **Webcam** | Puts the webcam picture in a corner of the area (5.4) |
| **✎ Annotate** | Start drawing on the screen (5.5) |
| **Options ▾** | Effects, countdown, quality, resolution, editing afterwards (5.3) |
| **● Start Recording / Cancel** | |

Checked before recording starts:
- With the microphone off, it asks whether to record without your voice.
- With the microphone on but no sound coming in, it tells you (check the laptop's mic-mute key, the Windows input volume, the mic chosen on the bar).
- With less than 1 GB free on the save drive, it asks first.
- A protected window (banking etc.) in the area is pointed out.

### While recording

![Recording bar while recording (shortcuts shown)](../images/en/r-bar-live.png)

Each button shows its shortcut underneath; they are grouped as **recording / drawing / sound**.

| Button | Shortcut | Action |
|---|---|---|
| ⏸ Pause / ▶ Resume | `Ctrl+Alt+F9` | |
| ■ Stop | `Shift+F9` | Stop and save |
| ✎ Draw / Pass-through | `Ctrl+Alt+D` | Screen drawing ↔ pass-through |
| 🔍 Zoom | `Ctrl+Alt+Z` | Magnify around the mouse (press again to return; the zoomed view is recorded) |
| 🧹 Clear | `Ctrl+Alt+X` | Erase everything drawn on the screen |
| Mic | `Ctrl+Alt+M` | Mute / unmute narration (silence is recorded meanwhile, so sync is kept) |
| System | — | System sound off / on |
| Volume | — | Adjustable while recording; double-click for 100 % |

- The recording bar and the drawing toolbar are **never in the video**.
- While recording the bar is see-through (solid on hover); drag its grip or an empty spot to move it.

## 5.3 Options (Options ▾ on the bar / Settings › Recording)

<img src="../images/en/r-menu-options.png" alt="Options ▾ menu of the recording bar" width="380">

**Effects (recorded into the video)**
- **Cursor highlight (yellow circle)** — makes the cursor easy to follow
- **Show clicks (left yellow · right blue)** — a ripple on every click (on by default)
- **Show shortcuts** — `Ctrl+C`, `Enter`, F-keys and so on at the bottom of the screen (ordinary typing is not shown)

**Other**
- **Start countdown**: none / 3 s (default) / 5 s
- **MP4 quality**: normal (smaller file — enough for lecture-like screens with little motion) / **high (default)** / best (small text and fast motion stay sharp; about 4× the size)
- **MP4 resolution**: as recorded / at most 1080p / at most 720p
- **MP4 frames**: 30 fps by default · **GIF frames**: 15 fps
- **Open Video Editor after recording** (MP4, on by default)
- **See-through bar while recording** (on by default)

> A hardware encoder on the graphics card (GPU) is used when there is one; otherwise encoding is done in software.

## 5.4 Webcam (your face in the video)

- Turn on **Webcam** on the recording bar and the camera picture appears in a corner of the area.
- **Drag**: move · **wheel**: size · **right-click**: shape (circle / rectangle) · mirror · camera · webcam off.
- If "camera access is blocked" appears, turn on *Let desktop apps access your camera* in **Windows Settings › Privacy › Camera**.

## 5.5 Screen annotation (drawing) · presentation

![Screen annotation — drawings on the screen and the toolbar](../images/en/r-live-scene.png)

![Screen annotation toolbar](../images/en/r-live-toolbar.png)

Draw on the screen for a presentation or screen sharing, recording or not. Drawings are recorded.

- **Start**: `Ctrl+Alt+D` · **Annotate** on the quick bar · Tray › Recording · Annotation › Screen Annotation / Presentation · **✎ Annotate** on the recording bar.
- **Draw mode**: you draw on the screen. **Pass-through mode** (`Tab` or `Ctrl+Alt+D`): drawings stay, clicks go to the program underneath.
- Finish: `Esc` in draw mode, or the close button on the toolbar.

### Keys in draw mode

| Key | Tool | Key | Tool |
|---|---|---|---|
| `P` | Pen | `H` | Highlighter |
| `G` | Laser pointer | `A` | Arrow |
| `L` | Line | `R` / `E` | Rectangle / ellipse |
| `T` | Text (`Enter` new line; `Ctrl+Enter`, `Esc` or a click elsewhere finishes) | `X` | Eraser |
| `S` | Spotlight (bright around the cursor, `Shift+Wheel` for size) | `Z` | Zoom (freezes the screen and magnifies at the cursor; draw on it; wheel: zoom; `Space`: follow on/off) |
| `W` / `B` | Whiteboard / blackboard | `C` | Clear all |
| `[` / `]` | Thinner / thicker (or the wheel) | `F` | Drawings fade: keep → 3 s → 5 s → 10 s |
| `K` | Keep laser drawings on/off | `Ctrl+Z` / `Ctrl+Y` | Undo / redo |

- Right-click: erase one drawing.
- Global shortcuts: `Ctrl+Alt+L` laser pen at once · `Ctrl+Alt+X` clear all (also in pass-through) · `Ctrl+Alt+Z` screen zoom.
- Options: show clicks in pass-through mode (ripple), show pressed shortcuts (Settings › Screen Annotation).
- Drawings have no frame and fade out briefly when erased, so they look natural in a video.
- Stopping a recording switches draw mode to pass-through, and annotation turned on for that recording closes once saving is done.

## 5.6 Watermark (your mark on videos)

<img src="../images/en/s-record.png" alt="Settings › Recording (with the watermark)" width="560">

Like a channel logo, your text and/or logo in a corner of every video: **Settings › Recording › Watermark**.

- A line of text and/or a logo image; position (corner), size and strength (up to solid 100 %); preview.
- Colour, gradient, letter effects (shadow, neon, outline, 3D), bold/italic, box.
- **MP4 recordings stay clean; the mark is added when the video editor saves** (can be left out per video in Save Options). Recordings without the editor and GIF recordings get it while recording.
- Style it live on the video in the video editor › **💧 Style the watermark** (Save Options or ✨ Titles·Transitions).

## 5.7 When recording does not work

| Symptom | Check |
|---|---|
| Your voice is not recorded | **Mic** on the bar is on, the right device under ▾, the laptop's mic-mute key, Windows Settings › System › Sound › Input volume |
| System sound error | A playback device (speakers/headphones) is connected |
| "Cannot start recording" | Follow the reason given (save folder missing, no permission, drive full, too little memory) |
| Parts of the video are black | Protected windows (banking etc. that block capturing) may record black |
| The recording bar is gone | If you moved it off screen, stop with `Shift+F9` |

Next: [6. Video Editor →](06-video-editor.md)
