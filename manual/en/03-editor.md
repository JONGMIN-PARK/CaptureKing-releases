# 3. Image Editor and Capture List

[← Capture](02-capture.md) · [Contents](README.md) · [Next: Categories →](04-categories.md)

The editor is CaptureKing's main window. It opens after a capture, or from **Tray › Open Editor**.

## 3.1 The window

![Image editor — a capture with marks, the capture list below and the category step panel on the right](../images/en/e-editor.png)

| Area | Contents |
|---|---|
| Top row | Capture · Scrolling capture · Recording · Organize Category · Record Steps · Save ▾ · Copy · Drag out · Pin · New Image ▾ · Image ▾ · Paste ▾ · Replace · Watermark · Extract text · Fix text · Personal data · (right) version · Trash · Settings |
| Tool row | ↶ ↷ · Select · Region · drawing tools · Text · Number · Callout · Spotlight · Magnifier · Cursor · Measure · Stamp · Sign · Pixelate · Crop |
| Option row | What the active tool (or the selected object) can change — look, colour, size, its own buttons; **Style** presets at the right end |
| Middle | The picture (canvas) |
| Right | Category step panel — when the capture is a category step: its title and description, ‹ Prev / Next › |
| Bottom | Capture list (3.9) |
| Status bar | Picture size · file name · hints · pixel position under the mouse · zoom |

- Zoom in / out `Ctrl+=` / `Ctrl+-`, fit `Ctrl+0`, actual size `Ctrl+1`.
- The **v-version** badge at the top right opens Check for Updates and the release notes. When a new version is ready it reads "Update x.y".

## 3.2 Files

| Action | Key | Notes |
|---|---|---|
| New capture | `Ctrl+N` | |
| Open | `Ctrl+O` | Save ▾ menu |
| Save | `Ctrl+S` | Saved with the marks (they stay editable when reopened) |
| Save as | `Ctrl+Shift+S` | |
| Copy to clipboard | `Ctrl+C` | The whole picture when no object is selected |
| Drag out to another app | — | Drag the button onto a messenger, mail or Explorer |
| Pin to screen | `Ctrl+P` | |
| Print | `Ctrl+Shift+P` | Wide pictures are printed in landscape |
| New image | `Ctrl+Shift+N` | White canvas of the same size · custom size/background · from the selection or the clipboard |

**Save ▾ menu**: Open · Save as · **work-steps GIF** · **Edit in another program** (Paint, a program of your choice, or one picked in Windows — saving there updates the capture here within a second or two, with the marks kept; `Ctrl+Z` takes it back).

<img src="../images/en/e-menu-file.png" alt="Save ▾ menu" width="320"> <img src="../images/en/e-menu-newimage.png" alt="New image menu" width="320">

## 3.3 Annotation tools

Every mark stays an **object** you can move, edit and delete later. Press a tool's key to switch at once.

| Tool | Key | Use |
|---|---|---|
| Select | `V` | Select, move, resize objects |
| Region | `Q` | Copy, cut, move or fill part of the picture (3.5) |
| Arrow | `A` | Several looks: curved, from a dot, double-headed … |
| Line | `L` | `Shift` for 45° steps |
| Rectangle / Ellipse | `R` / `E` | Outline, filled, dashed |
| Pen | `P` | Handwriting; strokes are grouped into one drawing, `Enter`/`Esc` to finish |
| Shapes · symbols | `G` | Gallery: check, cross, star, plus, block arrows, lightning, location pin, braces … |
| Highlighter | `H` | Highlight an area |
| Text | `T` | Three looks (bold + outline / plain / plain bold), font choice |
| Number stamp | `N` | ①②③ order; `[` / `]` change the next number by −1 / +1 |
| Callout | `O` | Text box with a tail |
| Spotlight | `S` | One place bright, the rest dimmed |
| Magnifier | `M` | Zoom lens on a part (shape, zoom, position, angle, opacity, connector lines) |
| Mouse cursor | `K` | Draws a cursor with a click mark |
| Measure | `U` | Distance between two points (px); the box look shows width × height |
| Stamp | `D` | Round / square seal, OK badge, your stamp or signature image (name, label and date under **My Stamp…**) |
| Sign | `W` | Prohibition, warning, mandatory and information signs; text can be changed |
| Pixelate | `B` | Hide things |
| Crop | `C` | Crop the picture |

### Working with marks

Choosing a tool changes the **option row** right below the tools:

| Arrow | Text |
|---|---|
| ![Arrow tool options](../images/en/e-tool-arrow.png) | ![Text tool options](../images/en/e-tool-text.png) |
| **Number stamp** | **Magnifier** |
| ![Number stamp options](../images/en/e-tool-step.png) | ![Magnifier options](../images/en/e-tool-magnifier.png) |
| **Stamp** | **Pixelate** |
| ![Stamp options](../images/en/e-tool-stamp.png) | ![Pixelate options](../images/en/e-tool-mosaic.png) |

The shapes · symbols gallery (`G`):

<img src="../images/en/e-shape-gallery.png" alt="Shapes and symbols gallery" width="520">

Some of the marks — shapes and symbols, arrow looks, rectangle looks, three stamps, handwriting, highlighter, watermarks:

![Examples of marks](../images/en/e-marks.png)

- **Option row**: choose a tool (or select an object) and its look, colour, size and own buttons appear right below. Looks are picked from picture buttons.
- **Style presets**: change colour, weight and look in one go, for this picture or the whole category.
- **Several objects**: `Ctrl+click` adds/removes; drag on an empty spot (left → right: only objects fully inside; right → left: anything touched); `Ctrl+A` selects all. Move them together (drag, arrow keys), delete them, or **click a palette colour to recolour them all**.

  ![Three objects selected — a colour in the option row changes them all](../images/en/e-multi-select.png)

- **Copy / paste**: `Ctrl+C` the selected objects → `Ctrl+V`, also into other captures (numbers continue).
- **Align · spacing**: while dragging, objects snap to other objects and to the picture's edges and centre, with guide lines (equal gaps show double arrows and pixel values). Hold `Ctrl` to drag without snapping. Select several, then right-click › align (left · centre · right · top · middle · bottom) or distribute evenly.
- **Objects underneath**: every `Alt+click` selects one layer further down; the right-click menu lists everything stacked at that spot.
- **Order**: bring to front `Ctrl+Shift+]` · forward `Ctrl+]` · backward `Ctrl+[` · send to back `Ctrl+Shift+[`.
- **Custom numbers**: double-click a number stamp, or right-click › Set Number… — enter `5`, `A`, `2-1` or `a-09` and the following numbers continue (a-09 → a-10). **Back to Automatic Number** is there too.
- Pressing on an existing mark with a drawing tool draws a new one on top. To grab an existing one use the select tool, `Ctrl+click` or right-click.
- `Esc` / `Enter` while drawing returns to the select tool.
- **Undo is kept per picture**: open another capture and come back, and `Ctrl+Z` still goes back through its steps (last 20 pictures).

## 3.4 Paste image · replace · watermark

<img src="../images/en/e-menu-paste.png" alt="Paste image menu" width="320">

- **+ Paste image ▾**: put another screen on top of this capture as a picture — a new capture, the clipboard (`Ctrl+V`) or a file. Resize keeping the ratio, border/shadow on or off, right-click › **Make the background transparent** (keep only the object). For collages.
- **Replace image**: swap in a new shot of the same screen. Marks are kept and moved to match the content.
- **Watermark**: lay text such as CONFIDENTIAL, TOP SECRET or a company name faintly over the whole picture. Preview, then apply; `Ctrl+Z` works.

## 3.5 Region tool (Q)

![Region selection — dashed area](../images/en/e-region.png)

1. `Q` → drag to select a region (dashed). **A single click picks the button, field, card, icon, label or link under it**, exactly.
2. With a region selected:
   - `Ctrl+C` copy / `Ctrl+X` cut / `Del` erase
   - drag inside it → move; `Ctrl+drag` → a copy
   - click a palette colour → fill with that colour
   - right-click → menu (keep only this region, erase and fill with the background, erase to white …)
   - `Esc` → clear the region
3. **Fill the gap with the background** (option row, on by default): a moved or erased area is filled with the background around it (flat colours and gradients). Off: it stays white.

A copied region pasted (`Ctrl+V`) into another capture or a new image lands **at the same place, without a border**. Image effects used while a region is selected apply to that region only.

## 3.6 Image menu

<img src="../images/en/e-menu-image.png" alt="Image menu" width="340">

| Group | Items |
|---|---|
| Size · direction | Resize (keeps ratio) · **Canvas size · margins** (pixels added or cut per side; edge colour, white, black or transparent) · rotate · flip |
| Adjust · effects | Grayscale · invert · brightness/contrast/saturation (preview) · blur · sharpen · **Make the background transparent** (tolerance slider) |
| Decorate | Border · shadow frame |
| Output | Print |

- **Eyedropper**: click the picture to take its colour for the current tool (`Esc` cancels).
- Transparent parts show as a checkerboard; saving as PNG or copying keeps the transparency.

## 3.7 Text in the picture

### Extract text (OCR)
The text-extraction button on the toolbar reads the picture's text and copies it.

### Fix text

![Fix text — a dashed box on every line that can be fixed](../images/en/e-textfix.png)

Change a typo, a name or a number in a screenshot **in its own font**.

1. **Fix text** (next to OCR) → a dashed box appears on every line of text.
2. Click the line → its letters are removed, the background closes over them, and you are typing in the same colour, size, weight and font.
3. Type, then `Esc`. The new text is an object: move it, double-click to edit again, `Del`, or `Ctrl+Z` for the original.

If the font was guessed wrong, change it with the **Font** button on the option row (search by Korean or English name).

**As a table** (right-click Fix text): every line of the screen in a table.
- type new text per line (the line being edited is shown on the picture)
- **Replace all** (find & replace)
- **Translate all** — on this PC into English, Korean, Japanese, Chinese, Vietnamese and more (the translation model is downloaded the first time, after asking)
- **Apply** → only the changed lines are rewritten in their own font, from the first changed word on. One `Ctrl+Z` undoes it all.

### Search by the text in pictures
`Ctrl+F` or the capture list's search box — finds captures by the text inside them (3.9).

## 3.8 Hiding personal data

| Original | Replaced with sample values |
|---|---|
| ![Original with personal data](../images/en/e-pii-before.png) | ![Result with sample values](../images/en/e-pii-after.png) |

<img src="../images/en/e-menu-pii.png" alt="Right-click menu of the personal-data button" width="360">

The **personal data** button (shield) finds e-mail addresses, phone numbers, resident registration numbers, card numbers, IP addresses and more, and hides them. The hidden parts are marks, so they can be removed or adjusted.

**Right-click** the button:
- choose what to look for; add words to always hide (names …)
- **How to hide**: pixelate / **replace with sample values** — `010-1234-5678`, `user@example.com`, `192.0.2.10` … written in the original letters' font, size and colour, so the screen looks natural with no real data.

To hide them in every step of a category at once: category window › **Mask Personal Info** ([chapter 4](04-categories.md)).

## 3.9 Capture list

The thumbnail list under the editor. Captures and **recordings (MP4/GIF)** are listed together.

### Layout

![Capture list docked on the left](../images/en/e-list-left.png)

- Drag the handle (☰) to dock the list **bottom · top · left · right**; drag its edge to resize.
- **⋯ menu**: list position · thumbnail size (small … extra large, also `Ctrl+Wheel`) · default layout · paste clipboard image · trash.

### Filters and search
- Chips: **All** · **🖼 Images** · **🎬 Videos** · **Uncategorized** · categories · **Tags**.
- Search box:
  - plain words — file name + **text in the picture** (background OCR index) + a video's captions, titles and narration
  - `#tag` — by tag
  - `app:program` — by the program captured (e.g. `app:excel`)
- Opening a result highlights the found word in the picture.

### Using the list
- Click: open · double-click (video): continue in the video editor
- Move the mouse across a video to preview its scenes
- With the list focused, `Ctrl+V` adds the clipboard image as a capture (its source is recorded)
- Drag captures onto the category window to add them as steps

### Right-click menus

**Before/after image** — numbered boxes are put on what changed, by themselves:

![Before/after image](../images/en/e-compare.png)

| On | Menu |
|---|---|
| A capture | Set Category · add/remove tags · Pin to screen · show in Explorer · copy path · Move to Trash · Delete permanently |
| 2 or more captures | **Export as animated GIF (slides)** |
| 2 captures | **Create Before/After Image** (before → after, numbered boxes on the changes) · **Mark what changed** (boxes and numbers on the newer capture, as marks) |
| A video | Open in the video editor · play in the default player · **Thumbnail** · tags · Explorer · copy path · trash |
| A category chip | Save new captures here · view this category · open in the organize window · rename · move forward/back · delete |

When a video is picked, the main window shows its thumbnail scene large, with ▶ / **Open in the video editor** / **Play in the default player** and its length, size and date.

![Recordings (▶) listed among the captures](../images/en/e-library-video.png)

## 3.10 Trash

- Deleted captures go to the **Trash** (trash button at the top right of the editor).
- In the trash: search · **restore** (category, tags and source come back too) · delete permanently.
- Kept for 30 days by default, then deleted for good — **Settings › General › Keep Trash for** (0 = never delete automatically).

Next: [4. Categories · Step Recorder · Manuals →](04-categories.md)
