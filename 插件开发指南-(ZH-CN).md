[English](Creating-Plugins-(EN)) | [Español](Crear-Plugins-(ES)) | **简体中文**

# pyDCE 自定义插件开发指南

本指南说明如何使用 **pyDCE** 稳定的公共插件接口（`core.plugin_api`，版本 `2`）来设计、编写、打包并测试自定义插件。

> [!IMPORTANT]
> 请**仅使用** `core.plugin_api` 提供的类与方法以及 pyDCE 内置的 Python 库。直接访问 `CanvasWidget` 或 `main.py` 的内部私有属性可能会导致插件在后续版本中失效。

---

## 1. 插件类型

在 `manifest.json` 中可声明两种插件类型（字段键名与取值固定如下）：

- **`"herramienta"`（工具类，`PluginTool`）**：交互式画布工具，激活后停留在当前状态。可接收鼠标与键盘事件、提供实时无损预览（`draw_preview` 或 `preview_layer`），并可打开独立的参数悬浮窗口（`PluginOptionsWindow`）。激活时会在**插件**菜单中显示勾选状态。
- **`"accion"`（动作类，`PluginAction`）**：单击菜单项时执行一次的操作（例如一键滤镜，或弹出模态设置框后执行的处理）。

---

## 2. `.7z` 插件包结构

每个插件打包为一个**无密码的 `.7z` 压缩包**（解压后最大体积限制为 **50 MB**），根目录包含以下文件（也兼容包含单一顶层文件夹的压缩方式）：

```text
my_plugin.7z
├── manifest.json     （必填）
├── plugin.py         （必填；文件名可在 "entrada" 中自定义）
├── icon.png          （必填；256×256 px，透明背景）
└── icon.ico          （可选；仅 Windows 参考图标）
```

### 安装安全校验
- 拒绝包含绝对路径或上级路径穿越（`../`）的压缩包。
- `entrada` 指定的文件必须以 `.py` 结尾且存在于压缩包内。
- 用户安装的插件会保存在 `core/plugins/`（若程序安装目录为只读，则自动回退到 `~/.pydce/plugins/`）。
- 新安装的插件默认为**禁用状态**，需用户在 **插件 → 管理插件...** 中勾选并点击确定后才会加载。

---

## 3. `manifest.json` 规范

包含 pyDCE 支持的全部 5 种界面语言（`es`、`en`、`fr`、`pt`、`zh-CN`）的完整示例（注意 JSON 键名由加载器固定）：

```json
{
  "id": "my_plugin",
  "version": "1.0.0",
  "autor": "你的名字",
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

### 字段说明

| 字段 | 必填 | 说明 |
|---|---|---|
| `id` | 是 | 唯一标识符：仅允许小写字母、数字和下划线（`^[a-z0-9_]{1,64}$`）。 |
| `version` | 是 | 版本号字符串（例如 `"1.0.0"`）。 |
| `tipo` | 是 | `"herramienta"`（交互工具）或 `"accion"`（单次动作）。 |
| `entrada` | 是 | 压缩包内的主 Python 文件路径（例如 `"plugin.py"`）。 |
| `clase` | 是 | `entrada` 中的入口类名（必须继承 `PluginTool` 或 `PluginAction`）。 |
| `icono` | 是 | `.7z` 内的 PNG 图标相对路径（推荐 `256×256` 透明底）。 |
| `nombre` | 是 | 按语言代码（`es`、`en`、`fr`、`pt`、`zh-CN`）映射的多语言字典或纯字符串。若缺少当前语言，依次回退至 `en`、`es`、`id`。 |
| `autor` | 否 | 显示在插件管理器中的作者名称。 |
| `descripcion` | 否 | 多语言字典或纯字符串，显示插件简介。 |
| `usa` | 否 | 工具激活时保留显示的顶部工具栏**现有**控件列表。支持 `"grosor"`（粗细）与 `"suavizado"`（平滑）。 |
| `atajo` | 否 | 单个英文字母 `A–Z`。**绝不覆盖程序默认或用户自定义的快捷键**；发生冲突时会自动忽略并在管理器中提示。 |

---

## 4. 可用依赖库

在打包发布的可执行版本（Windows、macOS、Linux）中，插件**只能导入 pyDCE 已内置的库**：

- **Python 标准库**（`math`、`json`、`os`、`re`、`random` 等）
- **PyQt6**（`PyQt6.QtCore`、`PyQt6.QtGui`、`PyQt6.QtWidgets`）
- **NumPy**（`numpy`）
- **OpenCV**（`cv2`）
- **Pillow**（`PIL`）
- **Requests**（`requests`）
- **py7zr**（`py7zr`）
- **pyDCE 插件接口**（`core.plugin_api`）

> [!NOTE]
> 如果插件尝试导入未内置的第三方库，pyDCE 会在启用时捕获异常，在插件管理器中标记为 `[错误]`，程序本身不会崩溃。

---

## 5. API 参考（`core.plugin_api`）

### 基类

#### `PluginTool`（对应 `"tipo": "herramienta"`）
按需重写以下方法即可：

```python
from core.plugin_api import PluginTool

class MyTool(PluginTool):
    def on_activate(self, api): ...            # 从插件菜单激活时调用
    def on_deactivate(self, api): ...          # 切换其他工具或退出时调用
    def mouse_press(self, api, event): ...     # 鼠标按下（event.position() 为画布像素坐标）
    def mouse_move(self, api, event): ...      # 鼠标移动 / 拖动
    def mouse_release(self, api, event): ...   # 鼠标松开
    def draw_preview(self, api, painter): ...  # 绘制在当前图层之上的无损叠加预览
    def preview_layer(self, api): ...          # 返回用于实时替换当前图层显示的 QImage（无损）
    def key_press(self, api, event) -> bool: ... # 若消费了按键（Enter、Esc、Ctrl+Z 等）返回 True
```

> [!TIP]
> **`draw_preview` 与 `preview_layer` 如何选择？**
> - 使用 **`draw_preview(api, painter)`** 在当前图层**上方**绘制参考线、临时笔触、轮廓或辅助控制点。
> - 当插件需要**擦除像素或改变区域透明度**（如去背景或破坏性滤镜）时，使用 **`preview_layer(api) -> QImage | None`**：它会直接在合成器中临时替换活动图层，实时露出透明棋盘格或下方图层，确认前不会改动 `api.capa_activa()`。

#### `PluginAction`（对应 `"tipo": "accion"`）

```python
from core.plugin_api import PluginAction

class MyAction(PluginAction):
    def ejecutar(self, api): ...
```

---

### `api` 对象（`PluginAPI`）

所有属性均实时读取程序当前状态：

| 属性 / 方法 | 类型 / 返回值 | 说明 |
|---|---|---|
| `api.plugin_id` | `str` | 来自 `manifest.json` 的插件 ID。 |
| `api.color_primario` / `api.color_secundario` | `QColor` | 当前主色与副色（包含 Alpha 通道）。 |
| `api.color_activo` | `QColor` | 当前鼠标按键对应的颜色（左键 = 主色，右键 = 副色）。 |
| `api.grosor` | `int` | 顶部工具栏当前的粗细数值（`>= 1`）。 |
| `api.alpha` | `int` | 主色的透明度（`0–255`）。 |
| `api.suavizado` | `bool` | 顶部工具栏当前的平滑开关状态。 |
| `api.idioma` | `str` | 当前界面语言代码（`es`、`en`、`fr`、`pt`、`zh-CN`）。 |
| `api.escala` | `float` | 当前缩放倍率（`1.0 = 100%`），可用于绘制屏幕恒定粗细的辅助线（`1.5 / api.escala`）。 |
| `api.texto(trad_dict, defecto="")` | `str` | 从 `{语言代码: 文本}` 字典中选取当前界面语言对应的文本。 |
| `api.tamano_documento()` | `QSize` | 当前画布的像素宽高。 |
| `api.capa_activa()` | `QImage` | 当前活动图层图像（**只读**，格式为 `Format_ARGB32_Premultiplied`）。 |
| `api.modificar_capa()` | `QImage` | 准备活动图层以便安全写入，并返回可写 `QImage`。 |
| `api.confirmar_cambios(nombre_historial)` | `None` | 刷新缓存、向**历史记录**写入撤销步骤（`Ctrl+Z`/`Ctrl+Y`）、标记文档已修改并重绘画布。 |
| `api.hay_seleccion()` | `bool` | 是否存在活动选区。 |
| `api.seleccion_path()` | `QPainterPath \| None` | 活动选区路径的副本，若无则返回 `None`。 |
| `api.seleccion_set_path(path, nombre_historial=None)` | `None` | 设置新的矢量选区路径，并可选写入历史记录。 |
| `api.seleccion_limpiar()` | `None` | 清除当前选区。 |
| `api.hay_recorte_flotante()` | `bool` | 是否存在浮动像素（如粘贴 `Ctrl+V` 或移动像素后）。 |
| `api.recorte_flotante()` | `(QPoint, QImage) \| None` | 当前浮动内容的位置与图像。 |
| `api.confirmar_recorte_flotante()` | `None` | 修改图层前将浮动像素固定到活动图层。 |
| `api.crear_ventana_opciones(...)` | `PluginOptionsWindow` | 创建继承 pyDCE 主题的参数弹窗（见第 6 节）。 |
| `api.refrescar()` | `None` | 请求重绘画布。 |
| `api.activar_herramienta_mover()` | `None` | 切换至**移动像素 (`V`)** 工具（适合建立选区后调用）。 |
| `api.desactivar()` | `None` | 退出当前插件工具并返回上一个内置工具。 |
| `api.mostrar_aviso(texto)` | `None` | 弹出以插件名称为标题的提示对话框。 |

---

## 6. 参数悬浮窗口（`PluginOptionsWindow`）

pyDCE 保持主工具栏与侧边面板结构不变，但允许任意插件通过 API 打开**专属参数弹窗**。窗口会自动继承当前主题（浅色 / 深色 / 跟随系统），并在切换工具、取消或插件出错时自动关闭：

```python
win = api.crear_ventana_opciones(
    titulo="参数设置",            # 可选；默认使用插件多语言名称
    ancho=340,                   # 最小宽度（像素）
    modal=False,                 # False = 非模态悬浮窗（可继续点击画布交互）
    on_change=lambda vals: ...,  # 任意控件变化时触发（内置 12 ms 节流防抖）
    on_apply=lambda vals: ...,   # “应用”按钮或 Enter 键
    on_cancel=lambda: ...,       # “取消”按钮、Esc 键或关闭窗口
    on_reset=lambda: ...,        # “重置”按钮
    on_undo=lambda: ...,         # 可选：窗口内独立的 Ctrl+Z，不影响画布历史
    on_redo=lambda: ...,         # 可选：窗口内独立的 Ctrl+Y / Ctrl+Shift+Z
)
```

### 可用控件
- `win.agregar_texto(texto)` → 自动换行的说明文本。
- `win.agregar_separador()` → 水平分隔线。
- `win.agregar_slider(clave, etiqueta, minimo, maximo, valor_inicial, sufijo="")` → 滑块 + 同步数字框 + 单项重置按钮 `↺`。
- `win.agregar_checkbox(clave, etiqueta, valor_inicial=False)` → 复选框。
- `win.agregar_combo(clave, etiqueta, opciones, valor_inicial=None)` → 下拉框（`opciones` 为 `(内部值, 显示文本)` 元组列表）。
- `win.agregar_boton_accion(etiqueta, callback)` → 独立操作按钮。
- `win.agregar_fila_botones([(etiqueta, callback, 可选图标路径), ...])` → 紧凑的水平按钮行（例如：撤销 / 重做 / 清除）。
- `win.valor(clave)` / `win.valores()` / `win.establecer_valor(clave, val, emitir=False)`。
- `win.mostrar()` → 自动添加底部标准按钮栏并显示窗口。

> [!TIP]
> **插件内部撤销（`Ctrl+Z`）：**若工具在 `key_press(api, event)` 中处理了 `Ctrl+Z` / `Ctrl+Y`，并向 `crear_ventana_opciones(...)` 传入 `on_undo` / `on_redo`，则在画布或参数窗中按 `Ctrl+Z` 只会撤销插件内部的误操作步骤，不会关闭弹窗或回退画布历史。

---

## 7. 最小可运行示例

### 示例 A：单次动作（`PluginAction`）—— 交换红蓝通道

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

        # Format_ARGB32_Premultiplied 在内存中按 B, G, R, A 排列
        bgra[:, :, [0, 2]] = bgra[:, :, [2, 0]]
        api.confirmar_cambios("交换红蓝通道")
```

### 示例 B：带参数窗口与实时预览的工具（`PluginTool`）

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
        self._win.agregar_slider("strength", "暗角强度：", 0, 100, 45, "%")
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
            api.confirmar_cambios("柔和暗角")
        api.desactivar()
```

---

## 8. 打包、注意事项与安全模式

### 打包为 `.7z`
使用 7-Zip、PeaZip 或 Python（`py7zr`）将 `manifest.json`、`plugin.py`、`icon.png` 压缩为无密码的 `.7z` 文件：

```python
import py7zr

with py7zr.SevenZipFile("my_plugin.7z", "w") as z:
    z.write("manifest.json", arcname="manifest.json")
    z.write("plugin.py", arcname="plugin.py")
    z.write("icon.png", arcname="icon.png")
```

### 关键技术要点
- **像素格式**：`QImage` 使用 `Format_ARGB32_Premultiplied`（小端字节序为 `B, G, R, A`）。对半透明像素进行色彩运算时，请先反预乘，写回前再重新预乘。
- **完全透明像素（`alpha == 0`）**：其在内存中的 RGB 值为 `(0, 0, 0)`。采样或分析颜色时务必过滤 `alpha > 0`，避免将透明区域误判为纯黑色。
- **不要在 `draw_preview` 或 `preview_layer` 中直接修改图层**：仅在调用 `api.modificar_capa()` 后写入像素，并以 `api.confirmar_cambios(...)` 结束。
- **故障隔离与安全模式**：
  - 若插件抛出 Python 异常，pyDCE 会自动禁用该插件、关闭其弹窗、提示错误摘要并恢复之前的工具，画布内容不会丢失。
  - 若程序在启用插件期间意外退出，下次启动会自动进入**安全模式**（所有已安装插件暂时禁用但不会删除，并随后提示紧急恢复画布）。
  - 也可随时使用命令行参数 `--safe-mode` 强制以无插件模式启动 pyDCE。
