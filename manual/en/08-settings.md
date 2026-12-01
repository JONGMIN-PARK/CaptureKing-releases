# 8. Settings · Troubleshooting

[← Shortcuts](07-shortcuts.md) · [Contents](README.md)

The settings window: **Tray › Settings…** · ⚙ at the top right of the editor · **Settings** on the quick bar. **Save** applies at once; **Cancel**, `Esc` or the window's X discard the changes.

## 8.1 Settings

### General

<img src="../images/en/s-general.png" alt="Settings › General" width="600">

| Setting | Description |
|---|---|
| Save folder | Where captures and recordings go (default `Pictures\CaptureKing`) |
| Keep Trash for | Deleted for good after N days (default 30, 0 = never automatically) |
| Startup · display | Start with Windows · desktop shortcut · quick bar at the top of the screen (auto-hide) |
| Theme | Follow Windows / light / dark |
| Language | 한국어 / English — applied as soon as you save |
| Updates | Look for and download new versions (every hour) · ask before installing · Check now |

### Capture

<img src="../images/en/s-capture.png" alt="Settings › Capture" width="600">

| Setting | Description |
|---|---|
| After capture | Open Editor / Show preview (screen corner) / Just save (notification) |
| Include the mouse cursor | |
| Adjust step after picking a region | Off: saved as soon as a region is picked |
| Capture only the window's content on click | Covered parts included, rounded corners transparent |
| Delayed capture | Seconds (default 3) |
| Files | Image format (PNG/JPG) · file name pattern ([2.10](02-capture.md#210-file-names-and-format)) |
| Clipboard | Copy after capture · what to copy (image / file path / both) · quote paths |

### Recording
Default format (MP4/GIF) · start countdown · include the cursor · open the video editor after recording · quality (MP4 frames, quality, resolution, GIF frames) · sound (system audio, microphone narration) · effects (cursor highlight, clicks, shortcuts, webcam) · **watermark** ([chapter 5](05-recording.md))

### Screen Annotation

<img src="../images/en/s-annotate.png" alt="Settings › Screen Annotation" width="600">

Show a ripple where you click in pass-through mode · show pressed shortcuts on the screen

### OCR

<img src="../images/en/s-ocr.png" alt="Settings › OCR" width="600">

Engine (PaddleOCR recommended / Windows OCR) · search the library by the text in captures (background OCR) · also read Vietnamese

### Shortcuts
See [chapter 7](07-shortcuts.md). Global shortcuts work while you use any other program.

## 8.2 Automatic updates

<img src="../images/en/s-update.png" alt="Downloading an update" width="460">

CaptureKing keeps itself up to date:

- New versions are looked for every hour (and soon after the PC wakes up) and downloaded in the background.
- Then it asks: **Install now / Later (asked again in 4 hours) / Skip this version**. It never asks during a capture, a recording or screen drawing.
- When an update is ready, the version badge at the top right of the editor reads "Update x.y" — click it to install. **Tray › Help · About › Check for Updates** checks right away.
- Turn off *Ask before installing* (Settings › General › Updates) to install silently as soon as no window is open; CaptureKing restarts by itself and tells you it was updated.
- Updates are verified by signature and SHA-256; a file that does not match is never installed.

## 8.3 Privacy

- Captures, videos and documents are all stored on this PC.
- OCR, auto captions, translation and AI description drafts are done **on this PC**; nothing is sent online.
- The internet is used only for update checks, the license status and the first download of models.
- Details: About window › Privacy Policy / Open-Source Licenses.

## 8.4 FAQ

**Q. `PrintScreen` opens the Windows Snipping Tool instead of CaptureKing.**
Turn off *Use the Print screen key to open screen capture* in Windows Settings › Accessibility › Keyboard, or choose another key in Settings › Shortcuts.

**Q. A shortcut does nothing.**
Another program may use the same keys. Pick another combination in Settings › Shortcuts. Some company security software also blocks keyboard hooks.

**Q. Positions are off on monitors with different scaling (100 % + 150 %).**
The picked area and the saved picture should match exactly; if not, please send a problem report. For documents, *scale captures from high-DPI screens to 100 %* (category › Export Settings) evens out the sizes.

**Q. Searching by the text in pictures finds nothing.**
Check that Settings › OCR › *search the library by the text in captures* is on. Indexing runs in the background and pauses while recording (the capture list shows "Indexing text n/m").

**Q. Auto captions or translation take long the first time.**
A model (a few GB) is downloaded the first time; afterwards it works offline. Without a GPU the CPU does the work, which is slower.

**Q. My save folder was on a USB stick that is now unplugged.**
CaptureKing starts normally and says it cannot open the save folder. Choose a folder again in Settings › General › Save folder.

**Q. The Word manual's table of contents has no page numbers.**
Answer **Yes** when Word asks to update the fields.

## 8.5 Report a problem · suggest an improvement

<img src="../images/en/s-problem-report.png" alt="Report a Problem · Suggest window" width="460">

**Tray › Help · About › Report a Problem · Suggest…**
- **Report a problem**: builds a zip with diagnostics (error log etc.) and opens a mail with the recipient filled in. Attach the zip and send it.
- **Suggestions and feedback**: sent as text only (also copied to the clipboard).

## 8.6 License

**Tray › License** (before registering) or the Help · About menu.
- **My PC code**: the code to give the seller when you get a key (**Copy**)
- **Request key**: enter the e-mail address for the key; a request mail with the PC code and version opens.
- Paste the **license key** → **Activate**. Moving to another PC: **Deactivate**, then contact the seller.
