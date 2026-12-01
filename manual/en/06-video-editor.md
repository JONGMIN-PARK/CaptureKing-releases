# 6. Video Editor

[← Screen Recording](05-recording.md) · [Contents](README.md) · [Next: Shortcuts →](07-shortcuts.md)

The editor that opens after a recording. From cutting and speed to auto captions, filler clean-up, automatic zoom, narration and lesson packages.

**Opening it**: automatically after recording · double-click a video in the capture list (or `Enter`) · **Open in the video editor** on the main window · Tray › Recording · Annotation › **Edit Video…**

> **Editing never changes the original.** The edit is remembered, so reopening continues where you left off; saving makes a new file. To start over, use **Reset Edit** on the right.

## 6.1 The window

![Video editor — preview, toolbar, timeline (caption, highlight, arrow, zoom tracks), properties](../images/en/v-editor.png)

| Area | Contents |
|---|---|
| Top — preview | The picture at the playhead. Drag texts, highlight boxes and zoom areas into place here |
| Middle — toolbar | ▶ · ✂ Cut · ⏩ Speed · 🔇 Silence · 🔊 Audio · Caption · 🎙 Auto Captions · Text · Highlight Box · Arrow · Pixelate · Spotlight · 🔍 Zoom · 🎯 Auto Zoom · ✨ Titles·Transitions · ＋ Add Video · ↶ ↷ |
| Below — timeline | Video track (scene thumbnails + sound waveform; sped-up parts marked 4×) · caption / text / highlight / zoom tracks · audio tracks |
| Bottom — saving | Save Options ▾ · GIF ▾ · 📄 Step Manual · 🎓 Lesson package · SRT Captions · Overwrite Original · **Save as New File** |
| Right — properties | Settings of the selected item, caption list, sound (noise reduction, background music), how-to, Reset Edit |

### Basics

![A range selected on the timeline (yellow)](../images/en/v-editor-select.png)

| Action | How |
|---|---|
| Play / pause | `Space` |
| Move | `←` / `→` 1 s · `Shift+←/→` 0.1 s · `,` / `.` one frame · `Home` / `End` |
| Select a range | **Drag on the video track**, or `I` (start) · `O` (end) |
| Clear the selection | `Esc` |
| Timeline | Wheel: scroll · `Ctrl+Wheel`: zoom |
| Retime an item | Drag its bar to move it, drag its ends to change its length |
| Delete | `Del` (the selected range or item) |
| Undo / redo | `Ctrl+Z` / `Ctrl+Y` |
| Save | `Ctrl+S` (Save as New File) |

## 6.2 Cut · Speed · Audio

| ✂ Cut | ⏩ Speed | 🔊 Audio |
|---|---|---|
| ![Cut menu](../images/en/v-menu-cut.png) | ![Speed menu](../images/en/v-menu-speed.png) | ![Audio menu](../images/en/v-menu-sound.png) |

- **✂ Cut**: delete the selected range · delete from the start to the playhead · delete from the playhead to the end.
- **⏩ Speed**: make the selected range faster / slower (sped-up parts are silent). `1× (normal speed)` puts it back.
- **🔊 Audio**: mute or change the volume of the selected range (remove a cough or a notification sound, raise a quiet voice), **Reduce voice noise** (fan, hum, hiss — applied to the saved file).

## 6.3 🔇 Silence — trimming pauses, fillers and fumbles

<img src="../images/en/v-menu-silence.png" alt="Silence menu" width="460">

### ✨ Tidy at once (captions · fillers · silence) — recommended
Makes captions first if there are none, then shows **fillers and silent parts in one list**. Review, then apply them together. Cancelling keeps the captions; after applying, one `Ctrl+Z` undoes it all.

### Clean up silent parts (preview and pick)

<img src="../images/en/v-silence.png" alt="Clean up silent parts" width="460">

![Parts marked on the timeline (red = cut, blue = screen work)](../images/en/v-silence-timeline.png)

Before anything changes, the silent parts are listed and marked on the timeline.
- **Red** — the screen stands still too → cut
- **Blue** — silent work on the screen (clicks, typing, a window opening) → kept or only sped up (a silent demonstration is never cut)
- **Strength**: pauses longer than light (2 s) · normal (1.2 s) · strong (0.7 s)
- What to do with each kind, untick single parts, click a row to see it
- With captions, speech is found from them, so keyboard sounds or noise no longer hide a pause.

### Clean up fillers and short sounds (um · uh · breaths)
Finds hesitations ('um', 'uh', '음', '어') and short no-word sounds (breaths, coughs) through speech recognition and cuts each on its sound, keeping a little pause on each side.
- During screen work **only the sound is muted**, so the picture never jumps
- A filler run into the next word is left alone; the filler also leaves the caption
- Each cut is faded briefly, so it never clicks.

### Find fumbles (screens gone back to · pauses · repeated clicks)
Finds where a screen recording wanders, with time and reason:
- **Detour**: the screen goes elsewhere for a moment and comes back exactly as it was (a window opened and closed, a cancelled action)
- **Pause**: nothing moves and nothing is said
- **Repeated clicks**: the same spot clicked again and again
- Ticked ones are **cut** or set to **4×** in one step; `Ctrl+Z`.

## 6.4 Captions

### By hand
**Caption** (`C`) → a caption at the playhead (or the selected range) → type it in the properties panel. `Ctrl+↑` / `Ctrl+↓` jump to the previous / next caption while proofreading.

### 🎙 Auto Captions

<img src="../images/en/v-menu-autocaption.png" alt="Auto Captions menu" width="460">

<img src="../images/en/v-autocaption.png" alt="Auto captions window" width="460">

- **Create captions from speech…** — choose the spoken language and the quality, then **Create captions**. Times follow the current edit (cuts and speed included).
  Recognition happens **only on this PC**; the model is downloaded once, then it works offline. Without a GPU it runs on the CPU (slower).
- **Translate captions…** — into another language on this PC (with the original / translation only).
- **Edit by script (leave out · fix · read again)…** — what was said, as a script:
  - leave a sentence out and that part of the video is cut
  - fix its words and the caption changes
  - **Read again**: the fixed sentence is read by the narration voice (the recorded voice is muted there; a longer reading slows the picture, down to half speed)
  - leave out all filler sentences; close long gaps between sentences (down to 0.4 s)
  - click a sentence's time to see it; all in one `Ctrl+Z`
- **Make language versions (captions · voice per language)…** — for each language picked, translated captions and, where a voice for that language is installed, a reading in it; saved separately as `name.en.mp4` + `name.en.srt`. The current edit is not changed.

### Caption looks
- Default: captions on a dark strip. 14 one-click **TV-style** looks (variety-show yellow / pink / white, rainbow pop, neon, 3D gold / red, fire, ocean gradient, breaking news, film subtitle / title, clean outline).
- Colour, gradients, letter effects (shadow, neon, outline, thick border, 3D), bold, italic.
- Entrances: pop, rise, slide in, slam, write on from the left, heartbeat.
- **SRT Captions** saves a `.srt` file (timed to the edited video, for YouTube and players).

## 6.5 On-screen marks — text, highlight, hide, zoom

![Pixelate, blur and spotlight on the video](../images/en/v-effects.png)

Add at the playhead (or the selected range), then **drag into place on the preview** and set the time with its timeline bar.

| Button (key) | Use | Properties |
|---|---|---|
| **Text** (`T`) | Text on the picture | Size · colour · bubble background · style |
| **Highlight Box** (`B`) | Rectangle highlight | Dim the rest (spotlight) |
| **Arrow** (`A`) | Point at something | Drag its ends on the preview |
| **Pixelate** (`M`) | Hide personal data | Pixelate / blur, rectangle / ellipse, strength — grows with a zoom |
| **Spotlight** (`L`) | One place bright | Rectangle / ellipse, how dark the rest is |
| **🔍 Zoom** (`Z`) | Smoothly magnify a part | Scale; the green rectangle sets the area — zooms in and back over 0.6 s |

### 🎯 Auto Zoom

<img src="../images/en/v-menu-autozoom.png" alt="Auto Zoom menu" width="460">

![Zoom following the clicks, with click callouts](../images/en/v-callouts.png)

Zooms and pans automatically to follow the clicks logged during recording.
- **Follow the clicks (n×)** / **Remove auto zoom**
- **Add a callout to every click** — a small label such as `Click 'Save'` beside each click until the next one, fading in and out. Its text can be edited; **Remove click callouts** takes them all away.
- Only MP4 recordings made with CaptureKing have a click log.

## 6.6 Sound tracks · narration · background music

In the **🔊 Audio** menu:
- **🗣 Add Narration (text → voice)…** — text read by a Windows voice, placed at the playhead
- **All Captions to Narration…** — every caption read aloud as narration
- **Add Sound File (at playhead)…** — sound effects or recordings; overlaps go to the next track
- **🎵 Add Background Music…** (mp3 · m4a · wav)
  - music volume · **Lower music while speaking** (automatic ducking) · fade in/out · loop when shorter than the video
  - **Change… / Remove background music**

> Lowering while speaking and noise reduction are not heard in the preview; they are **applied to the saved file**.
> Voices are the ones installed in Windows (add them in Windows Settings › Time & language › Speech).

## 6.7 ✨ Titles · transitions · joining videos

<img src="../images/en/v-menu-titles.png" alt="Titles · Transitions menu" width="460"> <img src="../images/en/v-menu-addvideo.png" alt="Add Video menu" width="380">

**✨ Titles·Transitions**
- Add an opening title · a title at the playhead · a closing screen · an image at the playhead
- Joins: nearest join to black / white · no transition · transitions at every join · remove all transitions
- **Fade in / out** (from and to black)
- **🎬 Cinema bars** — black bars above and below like a film (2.39:1), captions over them
- **💧 Style the watermark** — adjust the watermark live on the video ([5.6](05-recording.md#56-watermark-your-mark-on-videos))

**＋ Add Video**
- Append at the end · insert at the playhead
- **Overlay as Picture-in-Picture (at playhead)** — another video on top, as a rectangle or a circle (like a webcam). Drag to move, corners to resize, set its volume.

## 6.8 📄 Step Manual — a manual from one recording

<img src="../images/en/v-step-manual.png" alt="Create step manual" width="460">

For every click during the recording, the **screen just before the click** is taken, the click is marked and the title and description are filled in from the button pressed — saved as a **new category**. Export it as PDF, Word or PPT from the category window ([chapter 4](04-categories.md)).
- Clicks in parts you cut are left out.
- Works with MP4 recordings made with CaptureKing 1.38 or later.

## 6.9 🎓 Lesson package — everything a lesson needs

<img src="../images/en/v-package.png" alt="Create a lesson package" width="480">

Everything a lesson needs from one recording, in one folder:

| Item | Contents |
|---|---|
| Edited video (MP4) | The current edit |
| Step manual (PDF / Word) | The step manual made from the clicks |
| Hands-on practice page (HTML) | Learn by clicking the right spot on each screen |
| Captions (SRT) | When the video has captions |
| **Start here.html** | Plays the video (with captions) and opens each document — no scripts, so it works from a shared folder or a USB stick, printable |

Items this video cannot have (no click log, no captions) are greyed out with the reason. Your choices are remembered, and making it can be cancelled.

## 6.10 Saving

<img src="../images/en/v-menu-save.png" alt="Save Options menu" width="460">

<img src="../images/en/v-watermark.png" alt="Style the watermark window" width="420">

| Button | Action |
|---|---|
| **Save as New File** (`Ctrl+S`) | Saves `name_edited.mp4` — the original is kept |
| **Overwrite Original** | Replaces the original video with the edit |
| **GIF** | Saves an animated GIF (at most 960 wide, 12 fps) |
| **Save Options** | Original size / scaled down to N p (smaller, faster) · **Save selected range as new file** · watermark on/off · style the watermark |
| **SRT Captions** | Only the captions, as a file |

Progress is shown while saving and it can be **cancelled**. The saved video appears in the capture list at once, its thumbnail showing the edit.

## 6.11 A good order of work (lecture video)

1. Record → the editor opens
2. **🔇 Silence › ✨ Tidy at once** — captions plus fillers and silences cleaned up
3. **🔇 › Find fumbles** — remove the mistakes
4. **🎯 Auto Zoom › Follow the clicks**, click callouts if useful
5. **Pixelate** personal data
6. **✨ Titles·Transitions** — opening title, closing screen, fades
7. **🎵 Background music** (lower while speaking on)
8. **🎓 Lesson package** or **Save as New File**

Next: [7. Shortcuts →](07-shortcuts.md)
