**English** | [Español](Guía-Funcional-(ES)) | [简体中文](功能指南-(ZH-CN))

# Complete Functional Guide to pyDCE

A comprehensive user-level reference of every tool, menu, panel, and feature in **pyDCE**.

> [!NOTE]
> In most drawing tools, **left-click** applies the **primary color** and **right-click** applies the **secondary color**. Single-letter shortcuts shown in parentheses are the defaults and can be customized in *Options → Keyboard Shortcuts...*.

---

## 1. Tools

### Selection & Transform

1. **Rectangle Select (`S`)**
   - Dragging with the left button (or right button outside handles) creates a rectangular selection. On release (if larger than `2×2 px`), it automatically switches to **Move Pixels (`V`)**.
   - Holding **`Shift`** while dragging constrains the selection to a `1:1` square.
   - If a selection already exists, dragging its 8 handles resizes it (`Shift` locks aspect ratio), dragging inside moves it, and dragging any of the 4 corner handles with **right-click** rotates it (`Shift` snaps to `15°` increments).
   - **Arrow keys** nudge the selection by `1 px` (or `10 px` with `Shift`). `Esc` deselects.

2. **Ellipse Select (`C`)**
   - Works like Rectangle Select, creating an elliptical or circular selection.
   - Holding **`Shift`** constrains to a `1:1` circle. On release, automatically switches to **Move Pixels (`V`)**.
   - Supports moving, resizing (8 handles), and rotating (right-click on corners, `Shift` in `15°` steps) on an active selection.

3. **Lasso / Freeform Select (`L`)**
   - Lets you draw a freehand selection contour following the cursor.
   - Closes automatically when approaching the starting point (marked with a red circle) or on a **second click** to close the polygon. Upon closing, automatically switches to **Move Pixels (`V`)**.
   - Pressing **`Esc`** while drawing cancels the in-progress contour.
   - If a selection is already active, you can move, resize, or rotate it just like the other selection tools.

4. **Magic Wand (`W`)**
   - Clicking (left or right) on a pixel automatically selects the contiguous region of similar colors while preserving interior holes.
   - **Tolerance (`0%–100%`)** in the top toolbar controls how similar colors must be. Moving the slider dynamically recalculates the selection from the last clicked seed point.

5. **Move Selection (`M`)**
   - Moves, resizes (8 handles), or rotates (right-click on corners) **only the selection outline**, without moving or altering the image pixels.
   - Any pending floating pixels are committed to the layer first.
   - Clicking outside the selection deselects. **`Shift`** locks aspect ratio on resize and snaps rotation to `15°`. **Arrow keys** move the frame by `1 px` (`10 px` with `Shift`).

6. **Move Pixels (`V`)**
   - Lifts the pixels inside the selection into a floating layer (leaving transparency on transparent layers or the secondary color on opaque layers) so you can move, scale from the 8 handles, or rotate them by dragging the 4 corners with **right-click**.
   - Scaling and rotation are always resampled from the original lifted image to avoid cumulative quality loss.
   - **`Shift`** locks aspect ratio when scaling and snaps rotation to `15°`. **Arrow keys** move the content by `1 px` (`10 px` with `Shift`). Clicking outside or pressing **`Esc`** commits the pixels to the layer and deselects.

7. **Transform / 2D Mesh Warp (`I`)**
   - Activates a **16-point (4×4) bicubic warp mesh** over the active selection or floating image, plus a **top-center blue handle** to move the entire block without deforming it.
   - Dragging the 4 corners moves the outer envelope; dragging any of the 12 edge or interior control points smoothly curves the image in 2D.
   - **`Enter`** or clicking outside the mesh commits the warp to the layer. **`Esc`** cancels and restores the original layer.
   - Includes step-by-step internal undo/redo with **`Ctrl+Z`** and **`Ctrl+Shift+Z`** / **`Ctrl+Y`** before committing.

---

### Drawing & Painting

8. **Brush (`B`)**
   - Paints continuous strokes following the cursor while holding left-click (primary color) or right-click (secondary color).
   - Holding **`Shift`** constrains the stroke to a straight horizontal or vertical line depending on cursor movement.
   - **Width (`1–9999 px`)**, **Shape** (`Round` or `Square`), and **Smoothness** (enabled: anti-aliasing and velocity-adaptive mouse smoothing; disabled: direct 1:1 response without anti-aliasing).
   - Semi-transparent strokes maintain uniform opacity without darkening over themselves until you release the button. Respects the active selection.

9. **Pencil (`P`)**
   - Draws opaque strokes following the cursor with left-click (primary color) or right-click (secondary color). **`Shift`** draws straight horizontal or vertical lines.
   - **Width (`1–9999 px`)** and **Mode**:
     - **Pixelated**: crisp pixel-by-pixel drawing without anti-aliasing (ideal for fine detail or pixel art).
     - **Realistic**: simulates graphite with paper grain. Enables **Hardness (`1%–100%`)** (from firm, crisp lines to soft, diffused strokes), **Dust** (adds graphite specks around the stroke, stronger when drawing slowly), and **Smoothness** (cursor stabilization).
   - Respects the active selection.

10. **Eraser (`E`)**
    - Erases the active layer to transparent while holding left or right click.
    - **`Shift`** erases in a straight horizontal or vertical line.
    - Top toolbar options: **Width (`1–9999 px`)**, **Shape** (`Round` or `Square`), and **Smoothness** (soft or hard edges).

11. **Spray Paint (`A`)**
    - Sprays random particles within the cursor radius using left-click (primary color) or right-click (secondary color). **`Shift`** constrains the path to horizontal or vertical.
    - Options: **Width (`1–9999 px`)**, **Smoothness** (edge falloff), **Intensity (`1%–100%`)** (particle density and saturation speed), and **Drips** (when an area becomes saturated with paint, generates realistic vertical drips).

12. **Paint Bucket (`F`)**
    - Fills the contiguous area of similar color to the clicked pixel with the primary color (left-click) or secondary color (right-click).
    - **Tolerance (`0%–100%`)**: controls color similarity range; at `100%` it fills the entire layer or the entire active selection.

13. **Gradient (`G`)**
    - Dragging draws a linear gradient from the start point to the end point (a single click without dragging applies a full-width horizontal gradient). Respects the active selection.
    - **`Color` Mode**: blends from primary to secondary color (**right-click** reverses it: secondary to primary).
    - **`Transparency` Mode**: fades layer opacity from opaque to transparent (**right-click** reverses it: transparent to opaque).
    - **`Shift`** snaps the gradient direction to horizontal or vertical.

14. **Smudge (`U`)**
    - Drags and blends existing colors on the active layer as you move the cursor (left or right click).
    - Options: **Width (`1–9999 px`)** and **Intensity (`1%–100%`)** (smudge strength and blending).

15. **Clone Stamp (`X`)**
    - **Right-click**: samples a circular texture from the active layer at the current brush size (shows *"Stamp copied"* in the bottom bar).
    - **Left-click / drag**: stamps the sampled texture along the stroke, with a semi-transparent live preview attached to the cursor.
    - Options: **Width (`1–9999 px`)** and **Smoothness**.

---

### Lines, Shapes & Text

16. **Line / Curves (`O`)**
    - Dragging with left-click draws a straight line between two endpoints (with **`Shift`**, horizontal or vertical).
    - On release, enters **curve editing mode** with 4 control points (2 endpoints and 2 intermediate handles for cubic Bézier curving) plus a **blue handle** to move the whole curve.
    - **Right-click + drag** rotates the line/curve around its midpoint (`Shift` in `15°` steps). Dragging an endpoint while holding `Shift` straightens the curve back into a line.
    - **`Enter`**, **`Esc`**, or clicking outside commits the line to the layer; **`Ctrl+Z`** cancels an uncommitted line.
    - Options: **Width (`1–9999 px`)**, **Smoothness**, **Start Cap** and **End Cap** (`Flat`, `Round`, `Arrow`, `Circle`), and **Stroke Style** (`Solid`, `Short Dashed`, `Long Dashed`).

17. **Shapes (`H`)**
    - Dragging with left-click creates a live shape with 8 resize handles (**`Shift`** locks `1:1` aspect ratio).
    - While active, you can move it by dragging inside, resize from the handles, rotate with **right-click + drag** (`Shift` in `15°` steps), and change its type, width, colors, style, or corner rounding in real time.
    - Clicking outside commits the shape to the layer; **`Esc`** or **`Delete`** discards it; **`Ctrl+C`** / **`Ctrl+X`** copies/cuts it as a transparent PNG.
    - Options: **Width**, **Smoothness**, **Rounded** (smooth corners), **Shape Style** (`Outline Only`, `Solid Shape`, `Outline & Fill` using primary for border and secondary for fill), and **12 shapes**: `Rectangle`, `Triangle`, `Ellipse`, `Sparkle`, `Sun`, `Diamond`, `Cloud`, `Heart`, `Speech Bubble`, `Star`, `Daisy`, and `Hand`.

18. **Text (`T`)**
    - **Single click** starts point-text entry at the cursor; **dragging** creates a text box with automatic word wrapping. Left-click uses primary color; right-click uses secondary color.
    - While editing: supports Unicode/accented characters, text selection via mouse or `Shift + arrows`, `Ctrl+A`, `Ctrl+C`, `Ctrl+X`, `Ctrl+V`, resizing via 8 handles, and moving via the **top-center blue handle**.
    - Formatting changes (font, size, color, styles, or effects) apply only to the highlighted range if text is selected, or to the entire block otherwise.
    - Clicking outside or pressing **`Esc`** commits the text to the layer.
    - Top toolbar options: **Font**, **Size (`1–9999 px`)**, **Bold**, **Italic**, **Underline**, **Strikethrough**, **Alignment** (`Left`, `Center`, `Right`, `Justify`), and individually toggleable **Text Effects**: **Stroke** (`1–200` width + color), **Glow** (`1–200` width + color), and **Shadow** (`1–200` width + color + interactive 2D light-direction wheel).

---

### Retouch & Utilities

19. **Blur Area (`D`)**
    - Dragging defines an area (`Rectangular Area`, `Elliptical Area`, or `Freeform Area / Lasso`) and immediately shows a **live preview** of the effect.
    - If a selection is already active when switching to this tool, the live preview is applied to it immediately.
    - Options: **Selection** (rectangular, freeform, elliptical), **Mode** (`Pixelated` / block mosaic or `Gaussian` / smooth blur), and **Intensity (`0%–100%`)**, adjustable in real time.
    - Clicking again, switching tools, or pressing **`Esc`** commits the result to the layer.

20. **Color Picker / Eyedropper (`K`)**
    - Samples the exact pixel color under the cursor from the composite image.
    - **Left-click** (or drag): sets the **primary color**.
    - **Right-click** (or drag): sets the **secondary color**.
    - Displays a live preview ring around the cursor showing the sampled color.

21. **Zoom (`Z`)**
    - **Left-click**: zooms **in** (`×1.25`) centered on the clicked point.
    - **Right-click**: zooms **out** (`÷1.25`) centered on the clicked point.
    - **Drag a rectangle** (left or right button): zooms to fit that exact area in the viewport.
    - Enables the editable **Zoom (`10%–3000%`)** selector in the top toolbar.

---

## 2. Application Menus

### File Menu
- **New (`Ctrl+N`)**: Creates a new tab with custom width/height (`1–16384 px`, auto-filled from clipboard image dimensions if present), DPI (`72`, `96`, `300`, `600`, or custom), color profile (`sRGB`, `Adobe RGB`, `Display P3`, `CMYK`), background (`White` or `Transparent`), and *"Set as default"* option.
- **Open... (`Ctrl+O`)**: Opens `.pnn` projects or images (`PNG`, `JPG`, `WEBP`, `GIF`, `TIFF`, `BMP`, `ICO`, `TGA`, `PPM`) via the built-in file explorer. Warns if an image exceeds `50 MP`.
- **Recent**: Lists the last 5 opened files and lets you choose **Open in new tab** or **Insert into current canvas**.
- **Insert... (`Ctrl+Shift+O`)**: Inserts a local image into the current canvas. If larger than the canvas, offers **Expand Canvas**, **Fit Image**, or **Keep Original Size**.
- **Insert from Internet... (`Ctrl+Shift+W`)**: Opens the built-in online image search (Wikimedia Commons, Serper/Google Images, Pexels, Unsplash, Pixabay) with pagination, transparent PNG filter, optional white-background removal, and direct insertion.
- **Save (`Ctrl+S`)** / **Save As... (`Ctrl+Shift+S`)**: Saves in place or lets you pick format and export options (`PNG`, `.pnn`, `JPG`, `WEBP`, `GIF`, `TIFF`, `BMP`, `ICO`, `TGA`). Defaults to `.pnn` when the document has multiple layers.
- **Print... (`Ctrl+P`)**: Opens a print preview scaled proportionally to the page.
- **Export PDF... (`Ctrl+Shift+P`)**: Exports the flattened canvas to a `.pdf` file.
- **Exit (`Ctrl+Q`)**: Closes the application, prompting to save any modified tabs.

### Edit Menu
- **Undo (`Ctrl+Z`)** and **Redo (`Ctrl+Y`)**.
- **Cut (`Ctrl+X`)**, **Copy (`Ctrl+C`)**, and **Paste (`Ctrl+V`)**: Context-aware for both text (when Text tool is active) and pixel selections / system clipboard images (pasting an image activates **Move Pixels**).
- **Select All (`Ctrl+A`)**: Selects the entire canvas and activates **Move Pixels**.
- **Clear Selection (`Ctrl+D`)**: Deselects (committing any floating content first).
- **Invert Selection (`Ctrl+Shift+I`)**: Inverts the selected area.
- **Delete Selection (`Delete`)**: Clears selected pixels (or deletes characters while editing text).

### Image Menu
- **Resize Image... (`Ctrl+R`)**: Resamples all layers and the active selection in pixels or percentage, with optional aspect-ratio lock.
- **Resize Canvas... (`Ctrl+Shift+R`)**: Expands or crops the canvas using a `3×3` anchor grid and fill choice (`Transparent` or `White`).
- **Flip Horizontal** and **Flip Vertical**.
- **Rotate 90° Right** and **Rotate 90° Left**.

### Adjustments Menu
All dialog-based adjustments provide **live preview**, per-slider reset buttons (`↺`), a *Restore* button, and apply to either the active floating selection or the current layer:
- **Hue / Saturation... (`Ctrl+Shift+U`)**: Hue (`-180°` to `180°`), Saturation (`-100` to `100`), and Lightness (`-100` to `100`).
- **Brightness / Contrast... (`Ctrl+Shift+C`)**: Brightness and Contrast (`-100` to `100`).
- **Highlights & Shadows... (`Ctrl+Shift+H`)**: Highlights, Shadows, Clarity (`-100` to `100`), and Radius.
- **Exposure... (`Ctrl+Shift+E`)**: Exposure adjustment (`-100` to `100`).
- **Temperature & Tint... (`Ctrl+Shift+T`)**: Warm/cool (`Temperature`) and green/magenta (`Tint`).
- **Sepia... (`Ctrl+Shift+A`)**: Sepia tone with adjustable intensity (`0%–100%`).
- **Posterize... (`Ctrl+Shift+Z`)**: Reduces color levels (`2–255`) for `Red`, `Green`, `Blue`, and `Alpha`, with channel linking.
- **Color Curves... (`Ctrl+Shift+M`)**: Interactive curve editor per channel (`RGB`, `Red`, `Green`, `Blue`, `Luminosity`); left-click adds/drags points, right-click removes interior points.
- **Levels... (`Ctrl+L`)**: RGB histogram, channel toggles, input levels (Black, Gamma, White), output levels (Black, White), and *Auto* button.
- **Auto Levels (`Ctrl+Shift+L`)**: Immediate automatic contrast/levels stretch.
- **Black & White (`Ctrl+Shift+B`)**: Immediate grayscale conversion.
- **Invert Colors (`Ctrl+I`)**: Immediate RGB inversion.

### Options Menu
- **User Preferences...**: Configure theme (`System Default`, `Dark`, `Light`), language (`Español`, `English`, `Português`, `Français`, `简体中文`), grid/rulers/shortcuts visibility, ruler unit (`cm`, `in`, `px`), history RAM limit (`128–8192 MB`) with live usage readout, OpenGL hardware acceleration, default directory and save format, save colors on close, online image search toggle and API keys, plus **Delete preferences** (factory reset).
- **Keyboard Shortcuts...**: Interactive table to customize single-letter shortcuts for all 21 tools or restore defaults.

### View Menu
- Toggle visibility of each side dock (**Tools**, **Color**, **Layers**, **History**, **Advanced Color**) without closing the menu between clicks, plus **Reset Panels** to show all docks.

### Plugins Menu
- **Manage plugins...**: Install `.7z` plugin packages, and enable, disable, or remove installed plugins without restarting the application. Enabled plugins are listed below the separator, featuring error isolation and automatic safe-mode protection after unexpected shutdowns (`--safe-mode`). To build your own plugins, see [Creating Custom Plugins](Creating-Plugins-(EN)).

### Help / About Menu
- Opens **About pyDCE** showing the installed version, contact/repository links, and icon credits (on macOS, *Keyboard Shortcuts...* is also grouped under *Help*).

---

## 3. Panels & UI Bars

- **Top Toolbar**:
  - Quick actions: *New Tab*, *Open*, *Save*, *Cut*, *Copy*, *Paste*, **Crop to Selection**, and **Fit to Window**.
  - Contextual controls that appear automatically for the active tool.
- **Bottom Status Bar**:
  - Quick toggles for **Pixel Grid** (visible from `200%` zoom) and **Rulers**.
  - **7 alignment buttons** (left, right, top, bottom, center horizontal, center vertical, center both axes) for selections, shapes, lines, or transforms.
  - Editable **Zoom (`10%–3000%`)** selector and quick **`100%`** reset button.
  - Transient status messages (e.g., *"Autosaved"* or *"Stamp copied"*), canvas dimensions in pixels, and live cursor coordinates.
- **Rulers**:
  - Top horizontal and left vertical rulers synced to zoom, scroll, and DPI.
  - Left-clicking the top-left corner cycles units (`cm → in → px`); right-clicking cycles backward.
- **Color Panel**:
  - Overlapping Primary/Secondary swatches with swap button, **Alpha (`0–255`)** slider, fixed **70-color palette** (left-click = primary, right-click = secondary), and **21 custom saved slots** (click empty to save, click filled to load, `Shift+Click` to replace, `Ctrl+Click` to delete).
- **Advanced Color Panel**:
  - Interactive 2D spectrum box, **RGB (`0–255`)** sliders & numeric inputs, **Hex (`Hex.`)** field, and **HSV** sliders synced in real time with the main color panel and selected text.
- **Layers Panel**:
  - Layer list with checkerboard thumbnails, name, alpha percentage, and visibility eye toggle.
  - Supports multi-selection, drag-and-drop reordering, double-click rename, and context menu (rename, duplicate, delete, `0–100%` opacity slider, or merge selected layers).
  - Bottom buttons: *New Layer*, *Move Up*, *Move Down*, *Merge*, and *Delete*.
- **History Panel**:
  - Chronological list of actions. Clicking any entry jumps directly to that state (undone steps appear dimmed). Includes *Undo*, *Redo*, and *Clear History* buttons.

---

## 4. General Features

- **Multi-Tab Workspace**: Open, create, reorder, and close multiple documents simultaneously. **Double-clicking a tab title** lets you rename it. Switching tabs automatically commits pending edits (text, lines, shapes).
- **Single Instance**: Opening images or `.pnn` files from your system file manager loads them as new tabs in the existing window instead of launching a second instance.
- **Emergency Auto-Save & Recovery**: Saves background backups while you work (showing *"Autosaved"* in the status bar). After an unexpected crash, prompts to restore recovered canvases on next launch.
- **Quick Zoom & Navigation**: `Ctrl + Mouse Wheel` smoothly zooms in/out anchored at the cursor; normal wheel scrolling and scrollbars pan across the canvas.
- **Custom File Explorer**: Built-in dialog with Back/Forward/Up/Home history, editable path bar, live filename filter, *Icons* (4 thumbnail sizes), *List*, and sortable *Details* views, system quick places, customizable **Favorites**, and format-specific export options.
- **Live Themes & Languages**: Instant switching between Light, Dark, or System themes and all 5 languages (`Español`, `English`, `Português`, `Français`, `简体中文`) with no restart required.
