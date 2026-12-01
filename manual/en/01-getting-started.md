# 1. Getting Started

[← Contents](README.md) · [Next: Capture →](02-capture.md)

## 1.1 Installing and starting

1. Download `CaptureKing-<version>-win-x64.zip` from [Releases](https://github.com/JONGMIN-PARK/CaptureKing-releases/releases/latest).
2. Unzip it into any folder and run `CaptureKing.exe`. Nothing else (such as .NET) needs to be installed.
3. On the first start a short guide appears, and the CaptureKing icon is added to the **tray** at the right end of the taskbar.

> On company PCs where security software blocks unknown programs, ask your administrator to allow it.

- Turn on **Settings › General › Start with Windows** to start quietly in the tray when the PC starts.
- **Create a desktop shortcut** is on the same page. Starting the shortcut while CaptureKing is already running brings the editor (main window) to the front.
- To switch the UI language, use **Settings › General › Language** (한국어 / English). It applies at once, no restart needed.

## 1.2 Trial and license

<img src="../images/en/g-license.png" alt="License window" width="360">

- The first **7 days** are a full trial with no limits. The tray menu shows the days left.
- After the trial, CaptureKing switches to **demo mode**: saved captures, exported documents and screen recordings (MP4 / GIF) get a "Trial" watermark. Every feature keeps working.
- To register: **Tray › License** → copy **My PC code** and send it to the seller (or enter your e-mail address and press **Request key**) → paste the key you receive and press **Activate**. A key is bound to one PC.

## 1.3 The screens

### Tray menu (right-click the taskbar icon)

<img src="../images/en/g-tray.png" alt="Tray menu" width="280">

| Menu | What it does |
|---|---|
| **Capture region / window** | The basic capture (`PrintScreen`) |
| **Screen recording (MP4 / GIF)** | Starts a recording; while recording it becomes **Stop recording** |
| **Open Editor** | The image editor with the capture list |
| **Save Category ▸** | Where new captures go (Uncategorized / a category) |
| **License** | Shown during the trial and in demo mode — register a key |
| **Capture Modes ▸** | Active window · last region again · current monitor · full screen · delayed · scrolling · same region of window · extract text (OCR) |
| **Recording · Annotation ▸** | Edit Video… · Screen Annotation / Presentation · Screen zoom |
| **Categories · Tools ▸** | Organize · Export Categories… · Start Step Recorder · Copy Last Capture Path · Open Save Folder |
| **Settings…** / **Quick Bar** | The settings window; show / hide the quick bar |
| **Help · About ▸** | Guide · Tips… · Report a Problem · Suggest… · About… · Check for Updates |
| **Exit** | Quits (a recording being saved is finished first) |

### Quick bar

![Quick bar](../images/en/g-quickbar.png)

A thin blue handle at the top centre of the screen; it opens when the mouse touches it.

- Buttons: **Region · Window · All · Scrolling · Text** | **Recording · Annotate · Zoom** | **Steps · Editor** · save category | 📌 keep open · ⚙ settings · ✕ hide
- Drag the handle to move the bar (also to the top of another monitor).
- Click the category label to change **where new captures are saved**.
- Choose between always open and auto-hide. Once hidden, bring it back with **Tray › Quick Bar**.

### The editor (main window)

![The editor](../images/en/e-editor.png)

By default the editor opens after every capture: the toolbars at the top, the picture in the middle and the **capture list** at the bottom (or top, left, right). See [chapter 3](03-editor.md).

## 1.4 Where are files saved?

- Default save folder: `Pictures\CaptureKing` — change it in **Settings › General › Save folder**.
- **Tray › Categories · Tools › Open Save Folder** opens it.
- Captures (PNG/JPG), recordings (MP4/GIF), annotations and categories all live in this folder. Back up or move the folder as a whole.
- Annotations drawn in the editor are kept apart from the picture, so arrows, text and so on stay editable whenever you reopen a capture.

## 1.5 Your first capture

<img src="../images/en/g-guide.png" alt="Guide · Tips window (Help · About › Guide · Tips)" width="520">

1. Press `PrintScreen`. The screen dims slightly and a magnifier follows the cursor.
2. Drag over the part to capture. (To take a whole window, **click** it instead of dragging.)
3. Draw an arrow or a number with the toolbar next to the selection.
4. Press `Enter`: the capture is saved, copied to the clipboard and opened in the editor.

Next: [2. Capture →](02-capture.md)
