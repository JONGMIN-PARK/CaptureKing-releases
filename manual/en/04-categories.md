# 4. Categories · Step Recorder · Manuals

[← Image Editor](03-editor.md) · [Contents](README.md) · [Next: Screen Recording →](05-recording.md)

A **category** puts captures in order as **steps**. Give each step a title and a description, and export the category as a PowerPoint, Word or PDF manual.
(Example: a "How to sign up" category = step 1 home screen → step 2 sign-up button → step 3 enter details …)

## 4.1 The Organize · Export window

Open it with the category button on the editor toolbar, **Tray › Categories · Tools › Organize · Export Categories…**, or by right-clicking a category chip in the capture list › open in the organize window.

![Organize · Export window](../images/en/k-category.png)

- Top: category picker · **New Category** · delete (trash can) · at the right end **Save new captures here**
- Tools on the left: Add Capture · Window Region · Record Steps · Fit Window Size · Apply Style to All · Mask Personal Info · Translate · Find changed screens · Continue numbering · ⇅ renumber
- Output on the right: Copy · Narrated Video · Quick Manual · Full Manual · **Export** · ⚙ Export Settings
- Below: the steps (number · thumbnail · title · description · ↑ ↓ ✎ ✕)

### Creating and managing categories

| Task | How |
|---|---|
| Create | **New Category** (an existing name opens that category) — also **＋ New Category…** in the capture list and the quick bar |
| Rename | Edit the *category name* field, or right-click its chip in the capture list › Rename… |
| Order (in the list) | Right-click the chip › Move forward / Move back |
| Delete | **Delete** — only the order, step titles and descriptions go; **the capture files stay, as Uncategorized** |

### Collecting new captures in a category

- Tick **☑ Save new captures here** at the top right: from then on every capture (shortcuts, tray, step recorder) is saved as the next step of this category. Untick it and captures go to Uncategorized.
- The same setting is on the capture toolbar (**category** label), the quick bar and the **New captures → …** label above the capture list.
- Files saved into a category are named by the `{category}_{step}` pattern (4.7 Export Settings).

### Adding and arranging steps

| Task | How |
|---|---|
| Capture and add | **Add Capture** — pick a region and it becomes a step |
| Take the same part again | **Window Region** — the same place in the same app window as last time (even if the window moved) |
| Add captures you already have | Drag them from the editor's capture list, or right-click a capture › **Set Category** |
| Reorder | Drag the ☰ handle at the left of a step, or **Up / Down** |
| Title · description | Type straight into the fields beside the step (saved as you type) |
| Edit the marks | Click the thumbnail → opens in the editor; there `Alt+←` / `Alt+→` go to the previous / next step |
| Remove a step | **Remove from category** — the file stays as Uncategorized; `Ctrl+Z` brings the step back |

## 4.2 Step recorder (automatic captures)

Captures **automatically every time you click** in another program and adds each as a step. Like Windows' Steps Recorder, but the result is an editable manual straight away.

1. `Ctrl+Shift+F9` (or **Record Steps** in the category window, **Steps** on the quick bar). Without a chosen category, a new `Step recording yyyy-MM-dd HH:mm` category is made.
2. A "Recording steps — every click is captured" bar appears in the corner. Work as usual.

   <img src="../images/en/k-recorder-bar.png" alt="Step recorder bar" width="420">

3. **Pause** to stop for a moment; **Done** or `Ctrl+Shift+F9` to finish.
4. The **Create Quick Manual** window opens (4.4).

### Filled in for you
- A **cursor and click mark** where you clicked (marks, so they can be edited)
- **Step titles** from the button pressed: `Click 'Save'`, `Right-click 'File'`
- **Keyboard input** — shortcuts become steps (`Ctrl+S` → "Saves."), typed text goes into the description ("Types 'Alex' into the 'Name' field."). **Password fields are never recorded — only "(password entered)".**

### Step recorder settings (category window › ⚙ Export Settings)

<img src="../images/en/k-export-options.png" alt="Export Settings window (including the step recorder options)" width="480">

- **Capture scope**: Clicked window only (default) / Entire clicked monitor
- Add a cursor and click mark where you click
- Record keyboard input too

> **Tip**: before recording, use **Fit Window Size** to fix the target app window's size — every screenshot comes out the same size and the manual looks tidy.

## 4.3 Category tools

<img src="../images/en/k-window-size.png" alt="Fit Window Size" width="460">

| Button | What it does |
|---|---|
| **Fit Window Size** | Sizes the app window to an exact pixel size (e.g. 1280 × 800) — its visible size, without the shadow — and can *move it to the centre* |
| **Apply Style to All** | One style preset for the marks (arrows, shapes, numbers, callouts) of every step |
| **Continue numbering** | On: each picture's number stamps continue from the previous step (off: every picture starts at 1) |
| **Renumber** | Closes gaps in the numbers after reordering |
| **Mask Personal Info** | Finds e-mail addresses, phone numbers, resident registration numbers, card numbers and IPs in every step and pixelates them (as marks, adjustable later) |
| **Translate** | Translates every step's title and description into another language as a **new category** (copies of the pictures). Done on this PC; the translation model is downloaded once |
| **Find changed screens** | See 4.6 |

## 4.4 Quick manual — a document right away

<img src="../images/en/k-quick-manual.png" alt="Create Quick Manual" width="480">

Makes the document and opens it — no save dialog, titles filled in for you. Opens by itself when step recording ends, or from **Quick Manual** in the category window.

- **Format**: PowerPoint (recommended) · Word · PDF
- **Per slide (PowerPoint)**: 1 step (large) · 2 steps · 4 steps (overview)
- **Contents**: cover (title · author · date) · table of contents (PowerPoint) · *fill in titles of untitled steps* (window title, text in the picture) · open when done
- You can make it before polishing titles and descriptions; polish later and make it again (a file still open is saved under another name).

## 4.5 Full manual — several categories in one book

<img src="../images/en/k-full-manual.png" alt="Create Full Manual" width="520">

**Full Manual** binds several categories as **chapters** into one manual with a cover, a table of contents and chapter titles.

1. Document: title · subtitle · author · version
2. Chapters: tick the categories and order them with **Up / Down**
3. Format: **Word (recommended · easy to edit)** · PDF · PowerPoint
4. Contents:
   - table of contents (with page numbers in Word and PDF — answer **Yes** to "update fields" when Word opens it)
   - fill in titles of untitled steps
   - **Write AI description drafts for steps without one** — short descriptions from the text on the screen and the step title. **Done on this PC; nothing is sent online.** The model is downloaded the first time. Drafts can be wrong — read and fix them.
   - also save the AI drafts in the category (to polish later)

## 4.6 Find changed screens — keeping a manual up to date

![Find changed screens — old and new screen, changes boxed](../images/en/k-recheck.png)

When a program's update changes its screens, update the manual quickly:

1. **Capture the changed screens again** as usual (Uncategorized).
2. Category window › **Find changed screens**. Each new capture is matched to the step it shows and compared. (Without new captures, **Choose files…**)
3. For every step, old screen → new screen side by side, the changes boxed, with "n changes / no changes (up to date) / not taken again".
4. Tick the steps to update and press **Update ticked steps** → they get the new screen; **marks move along with the content, titles and descriptions stay**. The captures used can go to the trash.

## 4.7 Export

### Export ▾ formats

<img src="../images/en/k-menu-export.png" alt="Export menu" width="360">

| Format | Notes |
|---|---|
| PowerPoint (.pptx) | A slide per step |
| PDF (.pdf) | For printing and handing out |
| Word (.docx) | Easy to edit |
| Web page (.html, single file) | Pictures included in one file |
| **Practice HTML (follow along)** | Shows one step at a time; **you click the right spot to go on** |
| Markdown (.md + picture folder) | For wikis and Git docs |
| Excel table (.xlsx) | Step list with thumbnails, filters, prints one page wide |

### Other output
- **Copy**: titles, descriptions and pictures with formatting to the clipboard → paste into Word, Outlook, Notion …
- **Narrated Video**: an MP4 that shows the steps one by one and reads the descriptions with a **Windows voice**, opened in the video editor. (No voice installed? Add one in Windows Settings › Time & language › Speech, or make it with captions only.)
- **Animated GIF**: select 2 or more captures in the capture list › right-click › Export as animated GIF (a slide show of the work steps)

### ⚙ Export Settings
- **Picture width**: original size / at most N px (default 900)
- **Scale captures from high-DPI screens (125 %, 150 % …) to 100 %**
- thin grey border · soft shadow (HTML, Markdown, clipboard; PDF and Word always get a thin border)
- **Author** — the author and date line on the cover
- **File name pattern** (saving into a category): `{category}` (or `{manual}`) category name · `{step}` number · the usual tokens
- **Step recorder** options (4.2)

> A step manual can also be made from a screen recording — video editor › 📄 Step Manual ([chapter 6](06-video-editor.md)).

Next: [5. Screen Recording →](05-recording.md)
