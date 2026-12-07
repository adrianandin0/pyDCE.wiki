[English](Creating-Plugins-(EN)) | **Español** | [简体中文](插件开发指南-(ZH-CN))

# Guía para Crear Complementos (Plugins) en pyDCE

Esta guía explica cómo diseñar, programar, empaquetar y probar complementos personalizados para **pyDCE** utilizando la API pública estable (`core.plugin_api`, versión `2`).

> [!IMPORTANT]
> Utiliza **únicamente** las clases y métodos de `core.plugin_api` y las librerías incluidas con pyDCE. Acceder a atributos internos de `CanvasWidget` o `main.py` puede hacer que tu complemento deje de funcionar en futuras actualizaciones.

---

## 1. Tipos de complemento

Un complemento puede ser de dos tipos (definidos en `manifest.json`):

- **`"herramienta"` (`PluginTool`)**: herramienta interactiva que permanece activa sobre el lienzo. Recibe eventos de mouse y teclado, puede mostrar vista previa en vivo (`draw_preview` o `preview_layer`) y abrir su propia ventana flotante de parámetros (`PluginOptionsWindow`). Al activarla, aparece tildada en el menú **Complementos**.
- **`"accion"` (`PluginAction`)**: operación que se ejecuta una sola vez al hacer clic en el menú (por ejemplo, un filtro directo o una acción con diálogo modal).

---

## 2. Estructura del paquete `.7z`

Cada complemento se distribuye como un archivo **`.7z` sin contraseña** (tamaño descomprimido máximo: **50 MB**) con esta estructura en la raíz (también se admite una única carpeta raíz contenedora):

```text
mi_plugin.7z
├── manifest.json     (obligatorio)
├── plugin.py         (obligatorio; nombre configurable en "entrada")
├── icon.png          (obligatorio; 256×256 px, fondo transparente)
└── icon.ico          (opcional; solo referencia para Windows)
```

### Validaciones de seguridad al instalar
- No se permiten rutas absolutas ni referencias relativas hacia arriba (`../`).
- El archivo `entrada` debe terminar en `.py` y existir dentro del paquete.
- Los complementos instalados por el usuario se copian en `core/plugins/` (o en `~/.pydce/plugins/` si la carpeta de instalación es de solo lectura).
- Al instalar, el complemento queda **deshabilitado por defecto** hasta que el usuario lo habilite y confirme en **Complementos → Administrar complementos...**.

---

## 3. Especificación de `manifest.json`

Ejemplo completo con los 5 idiomas soportados por pyDCE (`es`, `en`, `fr`, `pt`, `zh-CN`):

```json
{
  "id": "mi_plugin",
  "version": "1.0.0",
  "autor": "Tu Nombre",
  "tipo": "herramienta",
  "entrada": "plugin.py",
  "clase": "MiPluginTool",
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

### Tabla de campos

| Campo | Obligatorio | Detalle |
|---|---|---|
| `id` | Sí | Identificador único: solo minúsculas, números y guion bajo (`^[a-z0-9_]{1,64}$`). |
| `version` | Sí | Cadena de versión (p. ej. `"1.0.0"`). |
| `tipo` | Sí | `"herramienta"` o `"accion"`. |
| `entrada` | Sí | Archivo Python principal (p. ej. `"plugin.py"`). |
| `clase` | Sí | Nombre exacto de la clase dentro de `entrada` (subclase de `PluginTool` o `PluginAction`). |
| `icono` | Sí | Ruta relativa al ícono PNG dentro del `.7z` (recomendado `256×256` con transparencia). |
| `nombre` | Sí | Diccionario de traducciones por código de idioma (`es`, `en`, `fr`, `pt`, `zh-CN`) o cadena simple. Si falta el idioma activo, respalda en `en`, luego `es`, luego el `id`. |
| `autor` | No | Nombre del autor mostrado en el administrador. |
| `descripcion` | No | Diccionario de traducciones o cadena simple con la ayuda breve del complemento. |
| `usa` | No | Lista de controles **ya existentes** de la barra superior que permanecerán visibles mientras la herramienta esté activa. Valores admitidos: `"grosor"`, `"suavizado"`. |
| `atajo` | No | Una sola letra `A–Z`. **Nunca pisa atajos del programa** (ni los predeterminados ni los personalizados por el usuario); si hay conflicto, el atajo se ignora y se avisa en el administrador. |

---

## 4. Librerías disponibles

En las versiones empaquetadas (ejecutables para Windows, macOS y Linux), tu complemento **solo puede importar librerías ya incluidas en pyDCE**:

- **Biblioteca estándar de Python** (`math`, `json`, `os`, `re`, `random`, etc.)
- **PyQt6** (`PyQt6.QtCore`, `PyQt6.QtGui`, `PyQt6.QtWidgets`)
- **NumPy** (`numpy`)
- **OpenCV** (`cv2`)
- **Pillow** (`PIL`)
- **Requests** (`requests`)
- **py7zr** (`py7zr`)
- **API de pyDCE** (`core.plugin_api`)

> [!NOTE]
> Si un complemento intenta importar una librería externa que no está instalada o empaquetada, pyDCE capturará el error al habilitarlo, marcará el complemento con `[error]` en el administrador y el programa continuará funcionando normalmente.

---

## 5. Referencia de la API (`core.plugin_api`)

### Clases base

#### `PluginTool` (para `"tipo": "herramienta"`)
Sobrescribe únicamente los métodos que necesites:

```python
from core.plugin_api import PluginTool

class MiHerramienta(PluginTool):
    def on_activate(self, api): ...            # Al seleccionarla desde el menú
    def on_deactivate(self, api): ...          # Al cambiar de herramienta o salir
    def mouse_press(self, api, event): ...     # Clic (event.position() en coords. de documento)
    def mouse_move(self, api, event): ...      # Movimiento / arrastre del cursor
    def mouse_release(self, api, event): ...   # Al soltar el botón del mouse
    def draw_preview(self, api, painter): ...  # Superposición encima de la capa (no destructiva)
    def preview_layer(self, api): ...          # Devuelve QImage que reemplaza la capa en vivo (no destructiva)
    def key_press(self, api, event) -> bool: ... # Devuelve True si consumió la tecla (Enter, Esc, Ctrl+Z...)
```

> [!TIP]
> **¿Cuándo usar `draw_preview` vs. `preview_layer`?**
> - Usa **`draw_preview(api, painter)`** para dibujar guías, trazos temporales, bordes o controles **encima** de la capa actual.
> - Usa **`preview_layer(api) -> QImage | None`** cuando tu complemento **elimina píxeles o vuelve transparentes zonas** (como un borrador de fondo o un filtro destructivo): reemplaza visualmente la capa activa mostrando el damero de transparencia o las capas inferiores reales sin modificar `api.capa_activa()` hasta que confirmes.

#### `PluginAction` (para `"tipo": "accion"`)

```python
from core.plugin_api import PluginAction

class MiAccion(PluginAction):
    def ejecutar(self, api): ...
```

---

### Objeto `api` (`PluginAPI`)

Todas las propiedades se leen en tiempo real según el estado actual de la interfaz:

| Propiedad / Método | Tipo / Retorno | Descripción |
|---|---|---|
| `api.plugin_id` | `str` | ID del complemento (`manifest.json`). |
| `api.color_primario` / `api.color_secundario` | `QColor` | Colores actuales del panel de color (incluyen canal alfa). |
| `api.color_activo` | `QColor` | Color correspondiente al botón pulsado (izquierdo = primario, derecho = secundario). |
| `api.grosor` | `int` | Grosor actual de la barra superior (`>= 1`). |
| `api.alpha` | `int` | Transparencia (`0–255`) del color primario. |
| `api.suavizado` | `bool` | Estado del interruptor de suavizado en la barra superior. |
| `api.idioma` | `str` | Código de idioma activo (`es`, `en`, `fr`, `pt`, `zh-CN`). |
| `api.escala` | `float` | Factor de zoom actual (`1.0 = 100%`), útil para dibujar guías de grosor constante en pantalla (`1.5 / api.escala`). |
| `api.texto(dict_trad, defecto="")` | `str` | Elige el texto en el idioma activo desde un diccionario `{codigo: texto}`. |
| `api.tamano_documento()` | `QSize` | Ancho y alto del lienzo actual en píxeles. |
| `api.capa_activa()` | `QImage` | Imagen de la capa activa (**solo lectura**, formato `Format_ARGB32_Premultiplied`). |
| `api.modificar_capa()` | `QImage` | Prepara la capa activa para escritura segura y la devuelve. |
| `api.confirmar_cambios(nombre_historial)` | `None` | Invalida la caché, registra un estado en el **Historial** (`Ctrl+Z`/`Ctrl+Y`), marca el documento como modificado y repinta. |
| `api.hay_seleccion()` | `bool` | Indica si existe una selección activa. |
| `api.seleccion_path()` | `QPainterPath \| None` | Copia del contorno de la selección activa, o `None`. |
| `api.seleccion_set_path(path, nombre_historial=None)` | `None` | Define una nueva selección vectorial y opcionalmente la guarda en el historial. |
| `api.seleccion_limpiar()` | `None` | Quita la selección actual. |
| `api.hay_recorte_flotante()` | `bool` | Indica si hay píxeles flotantes (tras pegar `Ctrl+V` o usar Mover Contenido). |
| `api.recorte_flotante()` | `(QPoint, QImage) \| None` | Posición e imagen del recorte flotante actual. |
| `api.confirmar_recorte_flotante()` | `None` | Estampa el recorte flotante sobre la capa activa antes de modificarla. |
| `api.crear_ventana_opciones(...)` | `PluginOptionsWindow` | Crea una ventana emergente con el tema activo de pyDCE (ver sección 6). |
| `api.refrescar()` | `None` | Solicita repintar el lienzo. |
| `api.activar_herramienta_mover()` | `None` | Cambia a la herramienta **Mover Contenido (`V`)** (útil tras crear una selección). |
| `api.desactivar()` | `None` | Sale de la herramienta del complemento y vuelve a la última herramienta del programa. |
| `api.mostrar_aviso(texto)` | `None` | Muestra un cuadro informativo con el título del complemento. |

---

## 6. Ventanas emergentes de opciones (`PluginOptionsWindow`)

La barra superior y los paneles principales de pyDCE no se modifican, pero cualquier complemento puede abrir una **ventana emergente propia** con controles personalizados que hereda el tema (Claro / Oscuro / Sistema) y se cierra automáticamente al cambiar de herramienta, salir o ante un error:

```python
ventana = api.crear_ventana_opciones(
    titulo="Mis opciones",       # Opcional; por defecto usa el nombre del plugin
    ancho=340,                   # Ancho mínimo en píxeles
    modal=False,                 # False = flotante (permite seguir haciendo clic en el lienzo)
    on_change=lambda vals: ...,  # Se dispara (con throttle de 12 ms) al mover cualquier control
    on_apply=lambda vals: ...,   # Botón "Aplicar" o tecla Enter
    on_cancel=lambda: ...,       # Botón "Cancelar", tecla Esc o cierre con X
    on_reset=lambda: ...,        # Botón "Restablecer"
    on_undo=lambda: ...,         # Opcional: Ctrl+Z dentro de la ventana sin tocar el lienzo
    on_redo=lambda: ...,         # Opcional: Ctrl+Y / Ctrl+Shift+Z dentro de la ventana
)
```

### Controles disponibles en `ventana`
- `ventana.agregar_texto(texto)` → etiqueta descriptiva con ajuste de línea.
- `ventana.agregar_separador()` → línea divisoria horizontal.
- `ventana.agregar_slider(clave, etiqueta, minimo, maximo, valor_inicial, sufijo="")` → slider + caja numérica sincronizada + botón individual `↺`.
- `ventana.agregar_checkbox(clave, etiqueta, valor_inicial=False)` → casilla de verificación.
- `ventana.agregar_combo(clave, etiqueta, opciones, valor_inicial=None)` → lista desplegable (`opciones`: lista de `(valor_id, texto_visible)`).
- `ventana.agregar_boton_accion(etiqueta, callback)` → botón individual.
- `ventana.agregar_fila_botones([(etiqueta, callback, ruta_icono_opcional), ...])` → fila horizontal de botones compactos (por ejemplo, Deshacer / Rehacer / Limpiar).
- `ventana.valor(clave)` / `ventana.valores()` / `ventana.establecer_valor(clave, val, emitir=False)`.
- `ventana.mostrar()` → añade los botones inferiores estándar y muestra la ventana.

> [!TIP]
> **Deshacer interno (`Ctrl+Z`) en plugins interactivos:** si tu herramienta maneja `Ctrl+Z` / `Ctrl+Y` en `key_press(api, event)` y pasa `on_undo` / `on_redo` a `crear_ventana_opciones(...)`, tanto los botones propios como `Ctrl+Z` en el lienzo desharán únicamente tus pasos internos sin cerrar la ventana ni alterar el historial del documento.

---

## 7. Ejemplos mínimos funcionales

### Ejemplo A: Acción rápida (`PluginAction`) — Voltear tonos RGB

```python
import numpy as np
from core.plugin_api import PluginAction


class IntercambiarRojoAzul(PluginAction):
    def ejecutar(self, api):
        if api.hay_recorte_flotante():
            api.confirmar_recorte_flotante()

        capa = api.modificar_capa()
        h, w = capa.height(), capa.width()
        ptr = capa.bits()
        ptr.setsize(h * capa.bytesPerLine())
        arr = np.frombuffer(ptr, dtype=np.uint8).reshape((h, capa.bytesPerLine()))
        bgra = arr[:, :w * 4].reshape((h, w, 4))

        # En Format_ARGB32_Premultiplied los canales en memoria son B, G, R, A
        bgra[:, :, [0, 2]] = bgra[:, :, [2, 0]]
        api.confirmar_cambios("Intercambiar R/B")
```

### Ejemplo B: Herramienta con ventana de opciones y vista previa (`PluginTool`)

```python
import cv2
import numpy as np
from PyQt6.QtCore import Qt
from PyQt6.QtGui import QImage, QPainter
from core.plugin_api import PluginTool


class ViñetaSuaveTool(PluginTool):
    def __init__(self):
        self._ventana = None
        self._orig = None
        self._cache = None
        self._sucio = True

    def on_activate(self, api):
        self._orig = api.capa_activa().copy()
        self._sucio = True
        self._ventana = api.crear_ventana_opciones(
            ancho=320,
            on_change=lambda _v: self._marcar_sucio(api),
            on_apply=lambda _v: self._aplicar(api),
            on_cancel=lambda: api.desactivar(),
        )
        self._ventana.agregar_slider("fuerza", "Intensidad:", 0, 100, 45, "%")
        self._ventana.mostrar()
        api.refrescar()

    def on_deactivate(self, api):
        self._ventana = None
        self._orig = None
        self._cache = None

    def _marcar_sucio(self, api):
        self._sucio = True
        api.refrescar()

    def _render(self):
        if self._orig is None or self._ventana is None:
            return None
        if not self._sucio and self._cache is not None:
            return self._cache
        fuerza = self._ventana.valor("fuerza", 45) / 100.0
        img = self._orig.copy()
        h, w = img.height(), img.width()
        ptr = img.bits()
        ptr.setsize(h * img.bytesPerLine())
        arr = np.frombuffer(ptr, dtype=np.uint8).reshape((h, img.bytesPerLine()))
        bgra = arr[:, :w * 4].reshape((h, w, 4))

        yy, xx = np.mgrid[0:h, 0:w]
        dist = np.hypot((xx - w * 0.5) / max(1.0, w * 0.5), (yy - h * 0.5) / max(1.0, h * 0.5))
        factor = np.clip(1.0 - fuerza * np.clip(dist - 0.3, 0.0, 1.5), 0.15, 1.0).astype(np.float32)
        bgra[:, :, :3] = np.clip(bgra[:, :, :3].astype(np.float32) * factor[:, :, None], 0, 255).astype(np.uint8)

        self._cache = img
        self._sucio = False
        return self._cache

    def preview_layer(self, api):
        return self._render()

    def _aplicar(self, api):
        res = self._render()
        if res is not None:
            capa = api.modificar_capa()
            p = QPainter(capa)
            p.setCompositionMode(QPainter.CompositionMode.CompositionMode_Source)
            p.drawImage(0, 0, res)
            p.end()
            api.confirmar_cambios("Viñeta suave")
        api.desactivar()
```

---

## 8. Empaquetado, pruebas y modo a prueba de fallos

### Empaquetar en `.7z`
Comprime directamente los archivos (`manifest.json`, `plugin.py`, `icon.png`) en un archivo `.7z` sin contraseña con 7-Zip, PeaZip o mediante Python (`py7zr`):

```python
import py7zr

with py7zr.SevenZipFile("mi_plugin.7z", "w") as z:
    z.write("manifest.json", arcname="manifest.json")
    z.write("plugin.py", arcname="plugin.py")
    z.write("icon.png", arcname="icon.png")
```

### Puntos técnicos importantes
- **Formato de píxeles:** `QImage` usa `Format_ARGB32_Premultiplied` (bytes en orden `B, G, R, A` en arquitectura little-endian). Si haces cálculos de color con transparencia, recuerda des-premultiplicar antes y volver a premultiplicar al guardar.
- **Píxeles transparentes (`alpha == 0`):** sus canales RGB en memoria son `(0, 0, 0)`. Si tu plugin analiza o muestrea colores de la capa, filtra siempre `alpha > 0` para no confundir transparencia con negro.
- **No modificar la capa en `draw_preview` ni `preview_layer`:** la capa real solo debe modificarse tras llamar a `api.modificar_capa()` y finalizar con `api.confirmar_cambios(...)`.
- **Aislamiento de errores y modo seguro:**
  - Si un complemento lanza una excepción de Python, pyDCE lo deshabilita automáticamente, cierra sus ventanas, muestra el resumen del error y vuelve a la herramienta anterior sin perder el lienzo.
  - Si el programa sufre un cierre abrupto mientras había complementos habilitados, en el siguiente inicio arranca en **modo a prueba de fallos** (todos los complementos pasan a deshabilitados sin borrarse, y luego se ofrece la recuperación de emergencia del lienzo).
  - También puedes forzar el arranque sin complementos ejecutando pyDCE con el parámetro `--safe-mode`.
