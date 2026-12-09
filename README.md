# ImageForge

A general-purpose image editor in one Tkinter window, built around small **plug-in tools**: adding a new
operation means adding one function.

![ImageForge](screenshot.png)

## Features

### Files and projects

- **Open / Save**: PNG, JPEG, TIFF, BMP, WebP, GIF and `.ifl` projects, plus SVG / SVGZ drawings, which can only be opened
  (turned into pixels at a chosen width, see *SVG* below), not saved (drag a file onto the window, or
  `pythonw ImageForge.pyw image.png`). *Save* never overwrites the original: the first save asks for a new name
  (`<name>_edited.png`, or `<name>_edited.ifl` when there are layers).
- **SVG**: an `.svg` / `.svgz` file opens (also as a layer, by drag-and-drop or from the recent files) after asking for the width in
  pixels; it is turned into pixels, so lines and text are no longer separate objects, and the SVG file itself is never written.
  *Open* offers 300 dpi (longer side kept within 1000-4000 px) on a white background; *Open as layer* keeps the transparency.
- **Files**: *File > Open recent*, *Export...* (format, JPEG quality, PNG compression, longest side, dpi; the project is untouched) and
  *Edit > Paste* (Ctrl+V: a picture on the clipboard becomes a layer, or opens as the picture when nothing is open). The window
  size and place, the last folders and the recent files are remembered in `%APPDATA%\ImageForge\settings.json` (written when
  the program is closed).
- **Projects**: *Save* with layers writes an `.ifl` project (a zip: `manifest.json`, `background.png`, one PNG per image
  layer; text layers keep their text, font and colour), which reopens with all layers and editable text. Saving as PNG/JPEG
  etc. writes the flattened picture and does not count as saved while layers exist (closing still asks). Ctrl+S goes back
  to the project once there is one; an image file is never overwritten silently.

### Selection and working area

- **Selection**: drag a rectangle; tools then act only inside it (a click outside it clears it). Drag inside it to move it,
  drag a handle (corners, edge midpoints) to resize it, arrow keys nudge it by 1 px (Shift: 10; with **Ctrl** they move what is inside it, one Undo step for a run of presses) once the image has been
  clicked. *Crop to selection*.
- **Working area** (the box at the top of the right panel, drawn with the **Select** buttons at the top of the toolbox): press **Rectangle**
  *before* choosing any tool, drag a rectangle on the picture, and every tool, brush and rectangle tool acts only inside it (a coloured label
  shows its size and place; X / Y / W / H can be typed; **Whole image** removes it, Esc cancels a definition in progress). It works with any
  tool already selected, which the plain drag does not (a brush or a layer tool uses the drag for itself). It is the same rectangle as the
  selection above: it can still be moved or resized with the handles, and Move area / Crop use it.
- **Shape selections** (same box; the **Magic wand** and **Lasso** buttons are in the toolbox): **Magic wand** (click a colour; *Tolerance* and *Contiguous* in the box; Shift adds, Ctrl removes,
  Shift+Ctrl keeps the overlap; Esc ends), **Lasso** (click the corners, or drag freehand; double-click, Enter or a click on the first
  point closes it; Shift adds, Ctrl removes), **Invert** (Ctrl+I), **Grow / Shrink** by N px and **Feather** (soft edge: tools then
  blend instead of cutting). The shape is the working area: every tool, brush, clone, Erase rectangle and layer respects it, the
  *Copy / Cut to layer* commands use it as the layer's transparency, and an outline of marching dashes shows it. Handles, nudging
  and *Move area* exist only for rectangles; *Crop to selection* uses the box around the shape.
- **Move an object**: select it with a rectangle, tick **Drag moves the content** (or hold Ctrl) and drag inside the
  selection: the pixels move and the old place is filled with white, black or the border colour; Shift copies instead.
  One drag is one undo step. The object stops at the image border.

### Layers

- **Layers** (tab *Layers*): pictures stacked over the Background, each with name, visibility, opacity (live while
  the slider is dragged) and position (X, Y). Make one from the selection (*Edit > Copy / Cut selection to layer*, Ctrl+J /
  Ctrl+Shift+J: a cut leaves a hole filled like *leaves*), from a file with its transparency (*Open as layer...*) or with
  *Add text*. Raise, lower, duplicate, delete, *Merge down* (onto the layer below or the Background), *Flatten all*.
  **On the picture**: click a layer to select it (a dashed blue frame shows it; in *Select / move*, *Move layer* and *Add text*), drag it to move it, and double-click a text, shape or scale bar to edit it. The **Move layer** tool drags the selected layer on the image (arrow keys nudge it). Every change is an undo step.
- **Tools act on what is selected in the Layers tab.** With the Background selected (or no layers) they change the
  Background; with an *image layer* selected they change that layer's own pixels (its transparency is kept; the live
  preview and the selection work as usual, the selection being cut to the layer). The eraser brush and *Erase / keep
  colours* have a **transparent** option for the paint: on a layer it erases to see through, on the Background it paints
  white. A *text layer* is not made of pixels: pixel tools refuse it (edit it with Add text, or merge it down first).
  *Drag moves the content* and *Cut/Copy to layer* work from the Background.
- **Rotate, flip and resize a single layer**: select an image layer and use *Rotate 90 / 180*, *Rotate (any angle)* (with
  live preview and the **Measure** button), *Flip* or *Resize* (percent or pixels): the layer is transformed around its own
  centre, its transparency is kept, and the new corners of a rotation are transparent (no light fringe at the edges). With the
  Background selected these tools change the whole picture and, if there are layers, ask to merge them first (so does
  *Auto-crop borders*); *Crop to selection* keeps the layers.

### Applying tools

- **Preview and Apply**: there is no Apply to remember. A tool shows its result as a live preview, and what is on screen is applied by itself when work
  moves on (another tool, Save, Export, Crop to selection); one Undo takes it back. The tools meant to be used as they come (**Local contrast**,
  **Auto contrast**, **Even out illumination**, **Grayscale**, and every tool without boxes) preview at once with their defaults; the others
  show nothing until a box or slider is touched (or *Preview* is ticked), so scrolling through the tool list changes nothing. Undo while only a preview
  is on screen just drops the preview. The two lines under the Undo / Redo buttons (and the *Edit* menu) say which step each one acts on.
- **Undo / Redo** of every step (Ctrl+Z / Ctrl+Y), limited to about 1 GB of history.
- Geometry tools change the whole image and ignore the selection; all other tools, the eraser brush included, are limited to it.
  The selection is the working area: a rectangle, or a shape made with the Magic wand or the Lasso.

### Tone and colour

- Tone: brightness / contrast, grayscale (with strength), invert, threshold (plug-in example)
- Adjustments: **Levels** (per channel or all; black / white points, gamma, output range), **Curves** (smooth monotone curve
  through five points), **Auto contrast** (with a clip percentage, one stretch or per channel), **Local contrast (CLAHE)**,
  **Even out illumination** (removes a slow brightness gradient), **Hue / saturation**, **Colour balance** (shadows / midtones /
  highlights) and **White balance** (pick a grey, gray world or brightest areas). *View > Histogram* (Ctrl+H) shows the values of
  the picture as it is now, preview included, per colour and as lightness, with log scale and a *working area only* option; with
  Levels open its black and white points are drawn on it.

### Filters, geometry and corrections

- Filters: sharpen (unsharp mask), Gaussian blur
- Filters and corrections: **Reduce noise** (median, bilateral, non-local means), **Morphology** (dilate, erode, open, close,
  outline, top-hat, black-hat), **Find edges** (Canny, Sobel, Laplacian), **Auto straighten** (finds the tilt of text, rules or
  straight edges and rotates it level; the angle is shown after Apply), **Perspective correction** (click the four corners of a
  page or slide seen at an angle), **Canvas size** (add or cut borders; layers keep their place), **Crop to aspect ratio** (1 : 1,
  3 : 2, 16 : 9 ..., from the centre or a side) and **Lens distortion** (barrel / pincushion).
- Geometry: auto-crop borders (uniform white / black / frame colour, tolerance, margin), rotate 90/180, rotate by any angle (with **Measure**: click two points of a line to level it), flip,
  resize (percent or pixels, choice of interpolation)

### Cleaning up and retouching

- Clean-up: erase / keep colours (**Pick** colours on the image, with tolerance and an
  optional widening of the area; paint with white, black, a **picked colour** (Pick it from the picture, or choose it), transparent or **inpaint**, which rebuilds the erased pixels from
  their surroundings so a line over a gradient or a photo fades into it - keep the area narrow, a wide hole gets smeared),
  **Remove marks** (pick the colour of small marks such as the red stars on a scheme: they are taken out with their fringe and
  what lay under them is rebuilt: the shading is filled side by side, and the dark outlines that enter a mark are joined to the ones
  that leave it, so rings, dividers and corners run on through; a line that runs along a mark rather than into it may need a touch-up
  with the Clone stamp), despeckle, flatten ink to one colour, join dashed lines (smooth strokes that follow the dashes), eraser brush (drag on the image; white, black, a picked colour or transparent; one stroke = one undo step)
- Retouch: **Clone stamp** (define the **source** first: press *Set source* and click on the picture, or type X / Y, or
  Ctrl+click while painting; a cyan cross marks it and follows the cursor while painting. Then paint where the copy should
  go: soft edge, opacity, *Aligned* keeps the offset between strokes) and **Clean brush** (paint over a spot, scratch or stray
  mark, it shows red; when the mouse button is released it is rebuilt from its surroundings). **Heal brush**: paint over a blemish, spot or wire
  (it shows green) and let go; *Classic* (instant, free) copies the texture from a similar place nearby and takes colour and
  light from the surroundings, good for small spots on skin, paper or grass; *LaMa (AI, local)* rebuilds the spot with the LaMa
  model (same set-up as Remove object (local, free): onnxruntime and `lama_fp32.onnx`), better for larger things or edges. All
  are limited to the selection and work on the selected layer's pixels.
- Retouch: **Dodge / burn** lightens or darkens by hand, as in a darkroom (faces, eyes, folds): choose *dodge* or *burn*, the tones it
  works on (midtones, shadows, highlights, all), the exposure, the size and the softness of the brush. The exposure belongs to the whole
  stroke; a second stroke adds more. Colours are kept and nothing clips.
- Areas: **Erase rectangle** (drag a rectangle, what is inside is erased on release: white, black, a colour **picked from the
  picture** (Pick) or chosen with a dialog (...), transparent on a layer, or inpainted) and **Move area** (drag a rectangle round something, then drag inside it to move it; Shift or its
  *Copy* box copies; the old place is filled as the *leaves* box says; on an image layer it works inside that layer)
- Adjustments: **Portrait retouch**, a one-step portrait finish: it finds the faces (OpenCV's frontal-face detector). When it misses some (a profile, a tilted or
  partly cut face), **Find faces** writes what it found in a list, **Mark faces** (or Ctrl+click) adds the ones clicked on, and the list can be
  edited by hand; yellow outlines show the faces on the picture, smooths the skin only where the colour is skin (eyes, lips, hair and glasses stay sharp), lifts
  the light on the face, shifts its warmth, and darkens the surroundings round a wide soft pool of light. Keep the amounts low.
- **Ctrl+click as a shortcut for Pick**: with a tool that has a Pick / Set source button, Ctrl+click on the picture does what the button
  does, without pressing it: the Clone stamp source, a colour to find (Erase / keep colours, Remove marks: added to the list), the
  colour to paint with (Eraser brush, Erase rectangle, Add text), and Ctrl+Shift+click the *paint with* colour of Erase / keep colours.

### Tools that use AI models or an online service

- Subject: the **Select subject** button (toolbox, Select group; also Edit menu) selects the main subject of the picture with one click, using a neural network (`isnet-general-use.onnx` from the rembg project, in the AI programs folder, plus `pip install onnxruntime`; about 3 seconds on a CPU). *Invert* then selects the background. **Remove background** (Clean-up) replaces the background with white, black, a picked colour, a blurred copy of the picture (portrait look) or, on an image layer, transparency. The model picks the most salient thing, which can include what the subject holds or sits on: correct with the threshold, grow / shrink or the Lasso.
- Clean-up: **Remove object (local, free)** is a 'magic eraser' (a neural network, LaMa, that runs on the local computer and sends nothing anywhere): select the object with the Lasso, Magic wand or Rectangle and press Apply; the selection (widened
  by about 12 % so the tint and reflection of glass or a bottle go too) is rebuilt from its surroundings by the LaMa neural network, on the CPU. It needs
  `pip install onnxruntime` and the LaMa model (`lama_fp32.onnx`, about 208 MB, e.g. the ONNX conversion at huggingface.co/Carve/LaMa-ONNX; check its
  licence before redistributing it), which goes with the other AI programs; *Tools > AI programs folder...* tells ImageForge where and remembers it.
  The first run of a session spends about a minute loading the model, then about ten seconds per piece; the window stays usable and Esc stops it. The fill
  is invented, plausible rather than true, and a little smoother than the photograph.
- Clean-up: **Remove object (API, paid)** is the other 'magic eraser': it sends a crop to an online service and redraws what was behind an object with a large generative model (Google Gemini image models through
  [OpenRouter](https://openrouter.ai)). **It costs money**: about 0.04 USD per object, charged to the OpenRouter credit, which the panel shows (*Refresh
  credit*). Select the object, describe it in words (or leave the box empty: the object at the centre of the crop, which is the one selected, is removed), press Apply: a window shows what will be sent (only a crop around the object, never the whole picture; a warning is shown
  if a face is in it), the estimated cost and the credit, and nothing is sent until the answer is yes. The answer is aligned to the original and pasted
  back only over the object, so the rest of the picture is unchanged. Set the key once with
  `[Environment]::SetEnvironmentVariable('OPENROUTER_API_KEY','<key>','User')`; it is never shown, saved or logged by ImageForge. *Help > Guide: removing
  objects* explains which of the four removal tools to use, how to use this one, tips, money, privacy and limits. What the model draws is invented
  (plausible, not true).
- Size: **Upscale (local, free)** makes the picture 2x or 4x larger with Real-ESRGAN (a photo model and a *drawings* one, for line art and diagrams) or waifu2x (the `-ncnn-vulkan` command-line programs, which are downloaded
  separately and need a GPU with Vulkan; *Tools > AI programs folder...* tells ImageForge where they are). It runs in the background (the window stays
  usable, Esc stops it; a progress bar and the time left are shown, read from the program's own percentages) and can take minutes: about 2.5 min per megapixel with Real-ESRGAN on an integrated Intel GPU. The detail it adds is invented, not
  recovered. For grainy or already enlarged pictures, *Shrink first* reduces the picture before the program enlarges it (the result is still 2x or 4x of the original). It does **not** remove objects. After an Upscale or a Resize the picture keeps its size on the screen if the view had been zoomed in, and the **Before** button (or hold `\`) shows the picture as it was before the last step at the same scale, so the two can be compared; Undo / Redo flip between them at the same scale too.

### Drawing and annotation

- **Drawing tools** (group Draw): **Pencil** (hard, jagged pixels, round or square tip), **Paintbrush** (soft round brush with size,
  hardness and opacity; the opacity is that of the whole stroke, so it never gets darker where a stroke crosses itself), **Fill
  bucket** (tolerance, only the joined area or everywhere, widen by a few pixels to cover the pale edge of a line) and **Gradient**
  (linear, radial, reflected or angle; foreground to background, foreground fading to transparent, or the other way; shown during
  the drag). They paint with the **foreground colour** (the two squares above the picture: click one to choose; Ctrl+click on the picture
  picks the foreground, Ctrl+Shift+click the background; **X** swaps, **D** resets to black and white). Shift+click draws a straight
  line from where the last stroke ended. They work on the Background or on the selected image layer (paint over a transparent layer
  makes it opaque), and only inside the working area or shape selection. One stroke is one Undo step.
- **Add text** (group Annotate): type the text (`\n` = new line), pick font, size, colour (type, **Pick** from the image or
  the colour dialog), rotation and opacity; **click on the image and type the text right there** (Enter = new line; Ctrl+Enter, or a click elsewhere, sets it as a layer; Esc cancels). The text stays
  editable: double-click it on the picture to retype it (or select its layer and change the boxes, then *Update layer*); drag it to move it (select *Background* in the Layers tab to add a second text).
- **Shapes and scale bars** (group Annotate): *Shapes* draws a line, arrow, double arrow, rectangle or ellipse (colour, width, dashed or
  dotted, arrow head size, optional fill, opacity): drag on the image, press the button, and it is a **layer**, so it can be restyled,
  moved, or one of its two ends dragged later (select its layer first). *Scale bar* draws a bar of a given length in the picture's
  units, with its label, as a layer too. The Background must be selected to add a second shape.

### Measuring

- **Scale and measurements** (menu *Measure*): the **Measure** tool measures a distance (drag), a path length (click the points,
  double-click or Enter ends), an angle (three clicks) or an area (polygon); the results are drawn on the picture (not part of it)
  and listed in *Measure > Measurements*, which can copy the table for a spreadsheet. **Calibrate from a measured length** (a known
  object or a ruler) gives the scale, which can also be typed or taken from the picture's dpi; then lengths and areas are given in
  real units, scale bars are the right size, and the scale is saved in a `.ifl` project. Measurements themselves are not saved.

### History, recipes and batch

- **History tab, recipes and batch**: the *History* tab lists every step of the picture; click one to go back (or forward) to it.
  A dot marks the steps a **recipe** can repeat on other pictures (tools applied to the whole picture or to a rectangle, and text /
  shape / scale-bar layers); brush strokes, moves and shape selections cannot be repeated and are listed as skipped. *Recipe > Save
  the steps so far* writes a `.ifr` file; *Run a recipe on this picture* applies one to the open picture; *Run a recipe on a folder*
  processes every picture of a folder (and its sub-folders, if asked) into another folder, in the same or a chosen format, with a name
  suffix and a JPEG quality, never over the originals unless told to. The same from a terminal:
  `python ImageForge.pyw --batch IN OUT --apply "Levels:gamma=1.4" --apply "Auto contrast" --format png --recursive`
  (or `--recipe file.ifr`); `python ImageForge.pyw --list-tools` lists the tools and their boxes.

### Interface and shortcuts

- **Where things are**: the mouse tools are in the **toolbox** at the left of the picture, as icon buttons in groups of two columns (hover for the
  name): **Select** (the arrow, Magic wand, Lasso, Select subject, Hand) at the top: the arrow is the base state, *Select / move* (no tool: drag selects a rectangle, drag inside it moves the frame, **Ctrl + drag** moves what is inside, **Ctrl+Shift + drag** copies it, as in Photoshop); choosing it or clicking the tool in use a second time leaves the current tool, then **Draw** (Pencil, Paintbrush, Eraser brush, Fill bucket, Gradient), **Retouch** (Clone stamp, Heal brush, Clean brush, Dodge / burn, Erase rectangle, Move area),
  **Annotate** (Add text, Shapes, Scale bar, Measure) and **Layers** (Move layer). The one-shot
  operations with a preview and an Apply button are in the *Tools* tab of the panel: four buttons choose the group (**Size** = size and
  orientation, **Adjust**, **Filters**, **Clean-up**) and the list under them shows its tools; the box above them **finds a tool** by typing
  part of its name or group (Ctrl+K; Enter picks the first match; it finds the mouse tools too). The *Tools* and *Image* menus hold the same
  tools. A plug-in's group gets its own button after these.
- **View**: the bar above the picture has **Center** (middle of the window, same zoom), **Fit** (fill the window and
  centre) and **100%**, plus a **Hand** button: while it is pressed, or while **Space** is held, dragging with the left
  button pans the VIEW instead of selecting (right/middle drag always pans it); it never moves layers or content: drag a layer with *Select / move* or *Move layer*. Wheel = zoom at the cursor.
  The status line shows the pixel under the cursor. The tool list is tall (about 20 rows); the line between it and the parameters below can be dragged.
- **Automatic fit**: the picture is fitted to the window when it is opened and every time the window (or the panel divider) is resized, until the view is zoomed (wheel, Ctrl +/-, 100%) or panned by hand; the **Fit** button (shown pressed while the automatic fit is on) turns it on again.
- **Keys**: `[` and `]` make the brush smaller or larger, `H` turns the Hand on and off, **Delete** / Backspace clears the selection (background colour, or transparent on a layer) and Shift+Delete fills it with the foreground colour, Shift+wheel scrolls sideways. None of them act while text is typed in a box.
- **Help > Keyboard shortcuts and mouse** (F1): every key and click combination, and whether it is the usual one in other editors (Photoshop, GIMP, Krita) or ours. Ctrl+Shift+Z also redoes.

## Adding a tool

Drop a `.py` file into `plugins/` (see [plugins/example_threshold.py](plugins/example_threshold.py)); it is loaded at
start-up and shows up in the tool list with sliders, boxes and a live preview generated from its parameters:

```python
@tool("Sepia", "Tone", [Param('strength', "Strength (%)", 'int', 100, 0, 100, slider=True)])
def sepia(img, strength):
    ...        # img: (H, W, 3) uint8, never modified in place
    return new_img
```

A broken plug-in is reported on the console and skipped. The same decorator works inside `ImageForge.pyw` for tools
that should ship with the program.

## Limits (what is and is not verified)

- Images are held as **8-bit RGB**: transparency is flattened onto white, 16-bit / grey / palette / CMYK are converted,
  and ICC profiles are not kept. EXIF orientation is applied on load; other metadata is dropped on save, except dpi.
- Tested on synthetic images and a scripted session with real Tk mouse events (selection drag, colour pick, angle pick,
  brush strokes, apply, crop, undo/redo, zoom, pan); the clean-up tools have not been tried on real scans; the unit tests
  cover the tools, history, file round-trips and plug-ins. Not tried on very large photos: the live preview recomputes
  the whole image, so heavy filters can lag on tens of megapixels (turn Preview off).
- SVG is drawn by [resvg](https://github.com/linebender/resvg) (package `resvg-py`): scripts and animations are not run, text uses
  the installed fonts, and folder batches skip SVG files. Tried on a matplotlib figure and on hand-written files (CSS classes,
  gradient, arrow marker, dashes), not on files from Inkscape or Illustrator.
- *Save* writes JPEG at quality 95 without chroma subsampling; *Export...* (Ctrl+E) lets the quality be chosen.

## If something does nothing

Painting tools (eraser, clone, clean) and the rectangle tools only touch the **selection**, if there is one, and the
**selected layer**: press **Esc** to drop a selection left by another tool, and click **Background** in the Layers tab to work on
the picture itself. The status line at the bottom says what is limiting a stroke and why it changed nothing. If the program
raises an internal error (there is no console with `pythonw`), the message appears there too and the details are appended to
`ImageForge_errors.log` next to the program: attach that file to a bug report.

## Requirements and tests

`pip install -r requirements.txt` (numpy, Pillow, OpenCV; tkinterdnd2 and resvg-py, for opening SVG files, optional). Run the tests with
`python -m unittest discover -s tests -v`. `python examples/make_screenshot.py` regenerates the screenshot.

## Licence

MIT, see [LICENSE](LICENSE).
