**English** | [Español](Crear-Plugins-(ES)) | [简体中文](插件开发指南-(ZH-CN))

# Creating Custom Plugins for pyDCE

This guide explains how to design, code, package, and test custom plugins for **pyDCE** using the stable public API (`core.plugin_api`, version `2`).

> [!IMPORTANT]
> Use **only** the classes and methods exposed by `core.plugin_api` and the libraries bundled with pyDCE. Accessing private attributes of `CanvasWidget` or `main.py` may break your plugin in future releases.

---

## 1. Plugin Types

A plugin can be one of two types (declared in `manifest.json`):

- **`"herramienta"` (`PluginTool`)**: an interactive tool that stays active on the canvas. It receives mouse and keyboard events, can render live non-destructive previews (`draw_preview` or `preview_layer`), and can open its own floating options window (`PluginOptionsWindow`). When active, it appears checked in the **Plugins** menu.
- **`"accion"` (`PluginAction`)**: a one-shot operation triggered when clicked in the menu (for example, a direct filter or an action with a modal dialog).

---

## 2. `.7z` Package Structure

Each plugin is distributed as a **password-free `.7z` archive** (maximum uncompressed size: **50 MB**) with the following files at its root (a single top-level wrapper folder is also accepted):

```text
my_plugin.7z
├── manifest.json     (required)
├── plugin.py         (required; filename configurable via "entrada")
├── icon.png          (required; 256×256 px, transparent background)
└── icon.ico          (optional; Windows reference only)
```

### Installation Security Checks
- Absolute paths and parent directory traversal (`../`) are rejected.
- The `entrada` file must end with `.py` and exist inside the archive.
- User-installed plugins are stored in `core/plugins/` (or `~/.pydce/plugins/` if the installation folder is read-only).
- Newly installed plugins start **disabled by default** until the user enables and confirms them in **Plugins → Manage plugins...**.

---

## 3. `manifest.json` Specification

Full example with all 5 languages supported by pyDCE (`es`, `en`, `fr`, `pt`, `zh-CN`). Note that the JSON field keys themselves are fixed by the loader:

```json
{
  "id": "my_plugin",
  "version": "1.0.0",
  "autor": "Your Name",
  "tipo": "herramienta",
  "entrada": "plugin.py",
  "clase": "MyPluginTool",
  "icono": "icon.png",
  "usa": ["grosor", "suavizado"],
  "atajo": "Q",
  "nombre": {
    "es": "Mi herramienta",
    "en": "My tool",
    "fr": "Mon outil",
    "pt": "Minha ferramenta",
    "zh-CN": "我的工具"
  },
  "descripcion": {
    "es": "Breve descripción mostrada en el administrador y en el menú.",
    "en": "Short description shown in the manager and menu.",
    "fr": "Courte description affichée dans le gestionnaire et le menu.",
    "pt": "Breve descrição exibida no gerenciador e no menu.",
    "zh-CN": "在插件管理器与菜单中显示的简短说明。"
  }
}
```

### Field Reference

| Field | Required | Details |
|---|---|---|
| `id` | Yes | Unique identifier: lowercase letters, digits, and underscores only (`^[a-z0-9_]{1,64}$`). |
| `version` | Yes | Version string (e.g., `"1.0.0"`). |
| `tipo` | Yes | `"herramienta"` (interactive tool) or `"accion"` (one-shot action). |
| `entrada` | Yes | Main Python file inside the archive (e.g., `"plugin.py"`). |
| `clase` | Yes | Exact class name inside `entrada` (must subclass `PluginTool` or `PluginAction`). |
| `icono` | Yes | Relative path to the PNG icon inside the `.7z` (recommended `256×256` with transparency). |
| `nombre` | Yes | Dictionary of translations keyed by locale (`es`, `en`, `fr`, `pt`, `zh-CN`) or a plain string. Falls back to `en`, then `es`, then `id`. |
| `autor` | No | Author name displayed in the plugin manager. |
| `descripcion` | No | Translation dictionary or plain string describing the plugin. |
| `usa` | No | List of **existing** top-toolbar controls to keep visible while the tool is active. Supported values: `"grosor"` (width), `"suavizado"` (smoothing). |
| `atajo` | No | Single letter `A–Z`. **Never overrides built-in or user-customized program shortcuts**; conflicting shortcuts are ignored with a notice in the manager. |

---

## 4. Available Libraries

In packaged builds (Windows, macOS, and Linux executables), your plugin can **only import libraries already bundled with pyDCE**:

- **Python standard library** (`math`, `json`, `os`, `re`, `random`, etc.)
- **PyQt6** (`PyQt6.QtCore`, `PyQt6.QtGui`, `PyQt6.QtWidgets`)
- **NumPy** (`numpy`)
- **OpenCV** (`cv2`)
- **Pillow** (`PIL`)
- **Requests** (`requests`)
- **py7zr** (`py7zr`)
- **pyDCE Plugin API** (`core.plugin_api`)

> [!NOTE]
> If a plugin imports a third-party library that is not installed or bundled, pyDCE catches the import failure when enabling it, marks the plugin as `[error]` in the manager, and keeps running normally.

---

## 5. API Reference (`core.plugin_api`)

### Base Classes

#### `PluginTool` (for `"tipo": "herramienta"`)
Override only the methods your tool needs:

```python
from core.plugin_api import PluginTool

class MyTool(PluginTool):
    def on_activate(self, api): ...            # Called when selected from the Plugins menu
    def on_deactivate(self, api): ...          # Called when switching tools or exiting
    def mouse_press(self, api, event): ...     # Mouse press (event.position() in document coords)
    def mouse_move(self, api, event): ...      # Mouse move / drag
    def mouse_release(self, api, event): ...   # Mouse button release
    def draw_preview(self, api, painter): ...  # Non-destructive overlay drawn above the layer
    def preview_layer(self, api): ...          # Returns a QImage replacing the active layer live
    def key_press(self, api, event) -> bool: ... # Return True if the key was handled (Enter, Esc, Ctrl+Z...)
```

> [!TIP]
> **When to use `draw_preview` vs. `preview_layer`?**
> - Use **`draw_preview(api, painter)`** to draw guides, temporary strokes, outlines, or handles **on top** of the active layer.
> - Use **`preview_layer(api) -> QImage | None`** when your plugin **erases pixels or introduces transparency** (such as a background remover or destructive filter): it visually replaces the active layer in the compositor so the checkerboard or underlying layers show through in real time without touching `api.capa_activa()` until confirmed.

#### `PluginAction` (for `"tipo": "accion"`)

```python
from core.plugin_api import PluginAction

class MyAction(PluginAction):
    def ejecutar(self, api): ...
```

---

### The `api` Object (`PluginAPI`)

All properties are read live from the current application state:

| Property / Method | Type / Return | Description |
|---|---|---|
| `api.plugin_id` | `str` | Plugin ID from `manifest.json`. |
| `api.color_primario` / `api.color_secundario` | `QColor` | Current primary and secondary colors (including alpha). |
| `api.color_activo` | `QColor` | Color matching the active mouse button (left = primary, right = secondary). |
| `api.grosor` | `int` | Current width from the top toolbar (`>= 1`). |
| `api.alpha` | `int` | Primary color transparency (`0–255`). |
| `api.suavizado` | `bool` | Current smoothing toggle state from the top toolbar. |
| `api.idioma` | `str` | Active UI locale code (`es`, `en`, `fr`, `pt`, `zh-CN`). |
| `api.escala` | `float` | Current zoom factor (`1.0 = 100%`), useful for screen-constant overlay sizes (`1.5 / api.escala`). |
| `api.texto(trad_dict, defecto="")` | `str` | Picks the string for the active language from a `{locale: text}` dictionary. |
| `api.tamano_documento()` | `QSize` | Active canvas width and height in pixels. |
| `api.capa_activa()` | `QImage` | Active layer image (**read-only**, `Format_ARGB32_Premultiplied`). |
| `api.modificar_capa()` | `QImage` | Detaches and prepares the active layer for writing, returning the mutable `QImage`. |
| `api.confirmar_cambios(nombre_historial)` | `None` | Invalidates render caches, pushes an undo entry to **History** (`Ctrl+Z`/`Ctrl+Y`), marks the tab modified, and repaints. |
| `api.hay_seleccion()` | `bool` | Returns `True` if there is an active selection. |
| `api.seleccion_path()` | `QPainterPath \| None` | Copy of the active selection path, or `None`. |
| `api.seleccion_set_path(path, nombre_historial=None)` | `None` | Sets a new vector selection path and optionally records a history state. |
| `api.seleccion_limpiar()` | `None` | Clears the current selection. |
| `api.hay_recorte_flotante()` | `bool` | Returns `True` if floating pixels exist (after `Ctrl+V` or Move Content). |
| `api.recorte_flotante()` | `(QPoint, QImage) \| None` | Position and image of the current floating cutout. |
| `api.confirmar_recorte_flotante()` | `None` | Commits floating pixels onto the active layer before editing. |
| `api.crear_ventana_opciones(...)` | `PluginOptionsWindow` | Creates a themed popup options window (see section 6). |
| `api.refrescar()` | `None` | Requests a canvas repaint. |
| `api.activar_herramienta_mover()` | `None` | Switches to **Move Content (`V`)** (useful after building a selection). |
| `api.desactivar()` | `None` | Exits the plugin tool and restores the previous built-in tool. |
| `api.mostrar_aviso(texto)` | `None` | Displays an information message box titled with the plugin name. |

---

## 6. Popup Options Windows (`PluginOptionsWindow`)

pyDCE keeps its main toolbar and docks unchanged, while allowing any plugin to open its own **compact popup options window** that automatically inherits the active theme (Light / Dark / System) and closes automatically when switching tools, cancelling, or on error:

```python
win = api.crear_ventana_opciones(
    titulo="My options",         # Optional; defaults to the plugin's localized name
    ancho=340,                   # Minimum width in pixels
    modal=False,                 # False = floating tool window (canvas stays interactive)
    on_change=lambda vals: ...,  # Fired (throttled at 12 ms) when any control changes
    on_apply=lambda vals: ...,   # "Apply" button or Enter key
    on_cancel=lambda: ...,       # "Cancel" button, Esc key, or window close button
    on_reset=lambda: ...,        # "Reset" button
    on_undo=lambda: ...,         # Optional: internal Ctrl+Z without touching canvas history
    on_redo=lambda: ...,         # Optional: internal Ctrl+Y / Ctrl+Shift+Z
)
```

### Available Controls
- `win.agregar_texto(texto)` → word-wrapped informational label.
- `win.agregar_separador()` → horizontal divider line.
- `win.agregar_slider(clave, etiqueta, minimo, maximo, valor_inicial, sufijo="")` → slider + synchronized spinbox + individual `↺` reset button.
- `win.agregar_checkbox(clave, etiqueta, valor_inicial=False)` → checkbox.
- `win.agregar_combo(clave, etiqueta, opciones, valor_inicial=None)` → dropdown (`opciones`: list of `(id_value, label)` tuples).
- `win.agregar_boton_accion(etiqueta, callback)` → full-width action button.
- `win.agregar_fila_botones([(etiqueta, callback, optional_icon_path), ...])` → compact horizontal row of buttons (e.g., Undo / Redo / Clear).
- `win.valor(clave)` / `win.valores()` / `win.establecer_valor(clave, val, emitir=False)`.
- `win.mostrar()` → appends the standard footer buttons and shows the window.

> [!TIP]
> **Internal Undo (`Ctrl+Z`) for interactive plugins:** if your tool handles `Ctrl+Z` / `Ctrl+Y` in `key_press(api, event)` and passes `on_undo` / `on_redo` to `crear_ventana_opciones(...)`, pressing `Ctrl+Z` on either the canvas or the popup window undoes only your plugin's internal steps without closing the window or affecting the document history.

---

## 7. Minimal Working Examples

### Example A: One-Shot Action (`PluginAction`) — Swap Red & Blue Channels

```python
import numpy as np
from core.plugin_api import PluginAction


class SwapRedBlueAction(PluginAction):
    def ejecutar(self, api):
        if api.hay_recorte_flotante():
            api.confirmar_recorte_flotante()

        layer = api.modificar_capa()
        h, w = layer.height(), layer.width()
        ptr = layer.bits()
        ptr.setsize(h * layer.bytesPerLine())
        arr = np.frombuffer(ptr, dtype=np.uint8).reshape((h, layer.bytesPerLine()))
        bgra = arr[:, :w * 4].reshape((h, w, 4))

        # Format_ARGB32_Premultiplied stores bytes in B, G, R, A order
        bgra[:, :, [0, 2]] = bgra[:, :, [2, 0]]
        api.confirmar_cambios("Swap R/B")
```

### Example B: Interactive Tool with Options Window & Live Preview (`PluginTool`)

```python
import numpy as np
from PyQt6.QtGui import QPainter
from core.plugin_api import PluginTool


class SoftVignetteTool(PluginTool):
    def __init__(self):
        self._win = None
        self._orig = None
        self._cache = None
        self._dirty = True

    def on_activate(self, api):
        self._orig = api.capa_activa().copy()
        self._dirty = True
        self._win = api.crear_ventana_opciones(
            ancho=320,
            on_change=lambda _v: self._mark_dirty(api),
            on_apply=lambda _v: self._apply(api),
            on_cancel=lambda: api.desactivar(),
        )
        self._win.agregar_slider("strength", "Strength:", 0, 100, 45, "%")
        self._win.mostrar()
        api.refrescar()

    def on_deactivate(self, api):
        self._win = None
        self._orig = None
        self._cache = None

    def _mark_dirty(self, api):
        self._dirty = True
        api.refrescar()

    def _render(self):
        if self._orig is None or self._win is None:
            return None
        if not self._dirty and self._cache is not None:
            return self._cache
        strength = self._win.valor("strength", 45) / 100.0
        img = self._orig.copy()
        h, w = img.height(), img.width()
        ptr = img.bits()
        ptr.setsize(h * img.bytesPerLine())
        arr = np.frombuffer(ptr, dtype=np.uint8).reshape((h, img.bytesPerLine()))
        bgra = arr[:, :w * 4].reshape((h, w, 4))

        yy, xx = np.mgrid[0:h, 0:w]
        dist = np.hypot((xx - w * 0.5) / max(1.0, w * 0.5), (yy - h * 0.5) / max(1.0, h * 0.5))
        factor = np.clip(1.0 - strength * np.clip(dist - 0.3, 0.0, 1.5), 0.15, 1.0).astype(np.float32)
        bgra[:, :, :3] = np.clip(bgra[:, :, :3].astype(np.float32) * factor[:, :, None], 0, 255).astype(np.uint8)

        self._cache = img
        self._dirty = False
        return self._cache

    def preview_layer(self, api):
        return self._render()

    def _apply(self, api):
        res = self._render()
        if res is not None:
            layer = api.modificar_capa()
            p = QPainter(layer)
            p.setCompositionMode(QPainter.CompositionMode.CompositionMode_Source)
            p.drawImage(0, 0, res)
            p.end()
            api.confirmar_cambios("Soft vignette")
        api.desactivar()
```

---

## 8. Packaging, Best Practices & Fail-Safe Mode

### Building the `.7z` Archive
Compress `manifest.json`, `plugin.py`, and `icon.png` into a password-free `.7z` archive using 7-Zip, PeaZip, or Python (`py7zr`):

```python
import py7zr

with py7zr.SevenZipFile("my_plugin.7z", "w") as z:
    z.write("manifest.json", arcname="manifest.json")
    z.write("plugin.py", arcname="plugin.py")
    z.write("icon.png", arcname="icon.png")
```

### Key Technical Notes
- **Pixel format:** `QImage` uses `Format_ARGB32_Premultiplied` (bytes ordered `B, G, R, A` on little-endian CPUs). When performing color math on semi-transparent pixels, unpremultiply first and premultiply back before writing.
- **Transparent pixels (`alpha == 0`):** their RGB bytes in memory are `(0, 0, 0)`. Always filter `alpha > 0` when sampling or analyzing layer colors so transparent areas are never mistaken for black.
- **Never mutate the layer inside `draw_preview` or `preview_layer`:** only modify pixels after calling `api.modificar_capa()` and finish with `api.confirmar_cambios(...)`.
- **Error isolation & Safe Mode:**
  - If a plugin raises a Python exception, pyDCE automatically disables it, closes its windows, displays the error summary, and restores the previous tool without losing your canvas.
  - If the application terminates abruptly while plugins are enabled, the next launch automatically starts in **Safe Mode** (all plugins are disabled without deleting them, followed by the standard emergency canvas recovery dialog).
  - You can also force a plugin-free launch at any time by passing `--safe-mode` on the command line.
