# 2. Capture

[← Getting Started](01-getting-started.md) · [Contents](README.md) · [Next: Image Editor →](03-editor.md)

## 2.1 Capture modes

| Mode | Default shortcut | Description |
|---|---|---|
| **Capture region / window** | `PrintScreen` | Drag for a region, click for the window under the mouse. The one you use most |
| **Capture active window** | `Alt+PrintScreen` | The window in front, at once |
| **Capture last region again** | `Ctrl+Alt+PrintScreen` | Exactly the region captured last time |
| **Capture full screen** | `Ctrl+PrintScreen` | All monitors |
| **Capture current monitor** | (none — set one in Settings) | The monitor the mouse is on |
| **Delayed capture** | `Shift+PrintScreen` | Starts picking after 3 s (adjustable) — for open menus and hover states |
| **Scrolling capture** | `Alt+Shift+PrintScreen` | Scrolls a long web page or document and stitches it together |
| **Capture same region of window** | `Ctrl+Shift+Alt+PrintScreen` | The same place in the same app window as last time — even if the window moved |
| **Extract text (OCR)** | `Ctrl+Shift+PrintScreen` | Reads the text in a region and copies it |

The same captures can be started from the quick bar, the tray menu and the editor toolbar.

## 2.2 While picking a region

<img src="../images/en/c-magnifier.png" alt="The magnifier while picking a region" width="480">

After `PrintScreen`, while the screen is dimmed:

| Action | Result |
|---|---|
| Drag | Select a region (across several monitors is fine) |
| Click / `Enter` | Capture the **window** under the mouse (menus, the tray calendar, notification cards and so on are windows too) |
| Mouse wheel | Step into smaller parts of the window (panels, areas) |
| `F` / `M` | Full screen / the monitor under the mouse |
| `L` | The region captured last |
| Arrow keys | Nudge 1 pixel (`Shift` = 10 pixels) |
| `C` | **Copy the colour code** of the pixel under the mouse |
| `S` / `R` | **Scrolling capture** / **record** that region |
| `Esc` | Cancel |

- The **magnifier** beside the cursor lets you hit the exact pixel. At the edge of a screen it flips inwards.
- A clicked window is captured **on its own** (including parts covered by other windows), with the rounded corners of Windows 11 made transparent. (Settings › Capture › *capture only the window's content on click*)
- When a window that blocks capturing (banking or security software) is included, a "Protected window included" notice appears.

## 2.3 After picking a region (capture toolbar)

![After picking a region — the selection and the capture toolbar](../images/en/c-overlay.png)

![Capture toolbar](../images/en/c-toolbar.png)

Once a region is picked, handles and a toolbar appear. Resize with the handles, draw marks right away, then save.
(Turn off the adjust step in Settings › Capture to save as soon as a region is picked.)

### Drawing tools on the toolbar (number keys 1–9)

Arrow · rectangle · ellipse · spotlight · highlighter · text · number stamp · callout · pixelate · pen · line · shapes/symbols

- Pick a colour from the palette and a look (dashed, filled …) from the look picker.
- `Ctrl+Z` / `Ctrl+Y` — undo / redo what you drew.

### Cut to a shape (transparent outside)

![Cut to a shape: circle · star · heart · free shape (checkerboard = transparent)](../images/en/c-shaped.png)

The toolbar's **shape** button → circle, star, heart, **free shape** … cuts the capture to that shape and makes the outside transparent. Add an outline colour and a shadow — ready to paste into PowerPoint or a proposal. A free shape follows the line you draw inside the region.

### Finishing

| Key / button | Result |
|---|---|
| `Enter` / double-click / **✓** | Save, then the *after capture* action (default: open the editor) |
| `Ctrl+T` **Pin to screen** | The picture stays on top of other windows (2.5) |
| `Ctrl+C` **Copy to clipboard only** | Copy without saving to the library |
| `Ctrl+Shift+C` **Save and copy file path** | Copies the saved file's full path as text |
| `Ctrl+E` **Open in Editor** | Save and open in the editor |
| `Ctrl+S` **Save as** | Choose the place and the name |
| **Category** label | The category this capture goes to (Uncategorized / a category) |
| `Esc` | Cancel |

## 2.4 After capture

Choose it in **Settings › Capture › After capture**:

- **Open Editor** (default) — polish it in the editor right away
- **Show preview (screen corner)** — only a small preview in the corner; while it is shown, `Ctrl+Shift+C` copies the file path
- **Just save (notification)**

Related options: *copy to the clipboard after capture* (on by default), *what to copy* (image / file path / image + file path), *quote paths that contain spaces*, *include the mouse cursor in captures*.

## 2.5 Pinned window

<img src="../images/en/c-pin.png" alt="Pinned window" width="520">

Keeps a capture floating above other windows — handy as a reference or for comparing.

| Action | Result |
|---|---|
| Drag | Move |
| Wheel / `Ctrl+Wheel` | Zoom / transparency |
| `Ctrl+C` / `Ctrl+Shift+C` | Copy the image / its full file path |
| Double-click / `Esc` | Close |
| Right-click | Open in Editor · actual size · see-through and more |

> **Tip — spot the difference**: make the pinned window see-through (`Ctrl+Wheel`) and lay it over the current screen; what changed shows at once.

## 2.6 Putting a capture's path into a prompt or terminal

Handy when you hand a screenshot to an AI chat or a terminal.

- `Ctrl+Alt+P` — **types the full path** of the last capture (or of the pinned window clicked last) at the cursor. The image on the clipboard is left alone.
- Example: pick a region → `Ctrl+T` (pin) → click the prompt box → `Ctrl+Alt+P`.
- With several pinned windows, click the one you want once, then press the shortcut.
- There is also **Tray › Categories · Tools › Copy Last Capture Path**.

## 2.7 Scrolling capture

1. `Alt+Shift+PrintScreen` (or `S` while picking) → pick the area that scrolls → **Start scrolling capture (Enter)**.
2. CaptureKing scrolls and stitches by itself, showing the height so far. **Do not move the mouse** meanwhile.
3. It stops at the end; press `Esc` to stop earlier.

## 2.8 Extract text (OCR)

<img src="../images/en/c-ocr.png" alt="Extracted text window" width="520">

1. `Ctrl+Shift+PrintScreen` → pick the area with text → **Extract text (Enter)**.
2. The recognised text is shown in a window and copied to the clipboard.

- The default engine is **PaddleOCR** (Korean, English, European languages, offline); switch to Windows OCR in Settings › OCR. Vietnamese is read too when the Windows Vietnamese OCR language pack is installed.
- Text can also be extracted from a capture in the editor (the text-extraction button on the toolbar).

## 2.9 Saving straight into a category

Make a category the **place for new captures**, and every following capture (shortcut, tray, step recorder) is added as its next step. Clear it and captures go to **Uncategorized**. You can set it from the capture toolbar, the quick bar, the capture list or the category window. See [chapter 4](04-categories.md).

## 2.10 File names and format

- **Settings › Capture › Image format**: PNG (default) / JPG
- **File name pattern**, default: `Capture_{yyyy}{MM}{dd}_{HH}{mm}{ss}_{fff}`

| Token | Meaning |
|---|---|
| `{yyyy}` `{MM}` `{dd}` `{HH}` `{mm}` `{ss}` `{fff}` | Date and time (to the millisecond) |
| `{app}` | The captured app |
| `{mode}` | The kind of capture |
| `{w}` × `{h}` | Picture size |
| `{n}` | Sequence number |

Captures saved into a category use their own pattern (default `{category}_{step}`) — change it in the category window › Export Settings.

Next: [3. Image Editor and Capture List →](03-editor.md)
