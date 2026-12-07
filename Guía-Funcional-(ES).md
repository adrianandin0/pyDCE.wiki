[English](Functional-Guide-(EN)) | **Español** | [简体中文](功能指南-(ZH-CN))

# Guía Funcional Completa de pyDCE

Listado exhaustivo de todas las herramientas, menús, paneles y funciones de **pyDCE** desde el punto de vista del usuario.

> [!NOTE]
> En la mayoría de las herramientas de dibujo, el **clic izquierdo** aplica el **color primario** y el **clic derecho** aplica el **color secundario**. Los atajos de una sola letra indicados entre paréntesis son los predeterminados y pueden personalizarse desde *Opciones → Atajos de teclado...*.

---

## 1. Herramientas

### Selección y Transformación

1. **Selección Rectangular (`S`)**
   - Arrastrando con clic izquierdo (o derecho fuera de los tiradores) crea un área de selección rectangular. Al soltar (si supera `2×2 px`), cambia automáticamente a la herramienta **Mover Contenido (`V`)**.
   - Mantener **`Shift`** al arrastrar fuerza un cuadrado perfecto (`1:1`).
   - Si ya existe una selección, arrastrar desde sus 8 tiradores permite redimensionarla (con `Shift` mantiene proporción), arrastrar desde el interior la mueve, y arrastrar desde cualquiera de las 4 esquinas con **clic derecho** la rota (con `Shift` en pasos de `15°`).
   - Las teclas de **flecha** desplazan la selección `1 px` (o `10 px` con `Shift`). `Esc` deselecciona.

2. **Selección Elíptica (`C`)**
   - Funciona igual que la Selección Rectangular, pero genera una selección ovalada o circular.
   - Mantener **`Shift`** fuerza un círculo perfecto (`1:1`). Al soltar, cambia automáticamente a **Mover Contenido (`V`)**.
   - Permite mover, redimensionar (con 8 tiradores) y rotar (clic derecho en esquinas, `Shift` en saltos de `15°`) sobre una selección existente.

3. **Selección Libre / Lazo (`L`)**
   - Permite dibujar un contorno a mano alzada siguiendo el cursor.
   - Se cierra automáticamente al acercarse al punto de inicio (marcado con un círculo rojo) o haciendo un **segundo clic** para cerrar el polígono. Al cerrarse, cambia automáticamente a **Mover Contenido (`V`)**.
   - Presionar **`Esc`** mientras se está trazando cancela el contorno en curso.
   - Si ya hay una selección activa, permite moverla, redimensionarla o rotarla igual que las otras selecciones.

4. **Varita Mágica (`W`)**
   - Al hacer clic (izquierdo o derecho) sobre un píxel, selecciona automáticamente toda el área contigua de color similar respetando huecos interiores.
   - **Tolerancia (`0%–100%`)** en la barra superior: controla qué tan parecidos deben ser los colores incluidos. Mover el deslizador actualiza en vivo la selección actual desde el último punto donde hiciste clic.

5. **Mover Selección (`M`)**
   - Mueve, redimensiona (8 tiradores) o rota (clic derecho en esquinas) **únicamente el contorno de la selección**, sin mover ni modificar los píxeles de la imagen.
   - Si había contenido flotante pendiente, lo fija primero en la capa.
   - Hacer clic fuera de la selección deselecciona. **`Shift`** mantiene proporciones al redimensionar y rota en pasos de `15°`. Las **flechas** mueven el marco `1 px` (`10 px` con `Shift`).

6. **Mover Contenido (`V`)**
   - Recorta los píxeles dentro de la selección como contenido flotante (dejando transparencia en capas transparentes o color secundario en capas opacas) y permite moverlos, escalarlos desde los 8 tiradores o rotarlos arrastrando con **clic derecho** en las 4 esquinas.
   - Escalar y rotar se calculan siempre desde la imagen recortada original para evitar pérdida de calidad acumulada.
   - **`Shift`** mantiene la proporción al escalar y bloquea la rotación cada `15°`. Las **flechas** mueven el contenido `1 px` (`10 px` con `Shift`). Hacer clic fuera o presionar **`Esc`** fija los píxeles en la capa y deselecciona.

7. **Transformar / Deformación por Malla 2D (`I`)**
   - Activa una rejilla de deformación de **16 puntos de control (4×4)** sobre la selección activa o imagen flotante, más un **tirador azul superior central** para mover el bloque completo sin deformarlo.
   - Arrastrar las 4 esquinas mueve la envolvente; arrastrar cualquiera de los 12 nodos interiores o de borde curva suavemente la imagen en 2D.
   - **`Enter`** o clic fuera de la malla aplica la deformación sobre la capa. **`Esc`** cancela y restaura la capa original.
   - Tiene deshacer/rehacer interno paso a paso con **`Ctrl+Z`** y **`Ctrl+Shift+Z`** / **`Ctrl+Y`** antes de confirmar.

---

### Dibujo y Pintura

8. **Pincel (`B`)**
   - Genera trazos continuos siguiendo el cursor mientras se mantiene presionado el clic izquierdo (color primario) o derecho (color secundario).
   - Mantener **`Shift`** restringe el trazo a una línea recta horizontal o vertical según la dirección del movimiento.
   - **Grosor (`1–9999 px`)**, **Forma** (`Circular` o `Cuadrada`) y **Suavizado** (activado: antialiasing y estabilización suave del trazo adaptada a la velocidad del mouse; desactivado: respuesta directa 1:1 sin antialiasing).
   - Los trazos semitransparentes mantienen opacidad uniforme sin oscurecerse sobre sí mismos hasta soltar el clic. Respeta la selección activa.

9. **Lápiz (`P`)**
   - Dibuja trazos opacos siguiendo el cursor con clic izquierdo (color primario) o derecho (color secundario). **`Shift`** traza líneas rectas horizontales o verticales.
   - **Grosor (`1–9999 px`)** y **Modo**:
     - **Pixelado**: trazo nítido píxel a píxel sin antialiasing (ideal para detalle fino o pixel art).
     - **Realista**: simula grafito con grano de papel. Habilita **Dureza (`1%–100%`)** (de línea firme y definida a trazo blando y difuso), **Polvo** (agrega partículas/migas de grafito alrededor del trazo, más visibles al dibujar despacio) y **Suavizado** (estabilización del cursor).
   - Respeta la selección activa.

10. **Goma de Borrar (`E`)**
    - Borra el contenido de la capa activa dejándolo transparente mientras se mantiene presionado el clic (izquierdo o derecho).
    - **`Shift`** borra en línea recta horizontal o vertical.
    - Opciones en barra superior: **Grosor (`1–9999 px`)**, **Forma** (`Circular` o `Cuadrada`) y **Suavizado** (bordes suavizados o duros).

11. **Aerosol / Spray (`A`)**
    - Pulveriza partículas aleatorias dentro del radio del cursor con clic izquierdo (color primario) o derecho (color secundario). **`Shift`** restringe el recorrido a horizontal o vertical.
    - Opciones: **Grosor (`1–9999 px`)**, **Suavizado** (atenuación en los bordes), **Intensidad (`1%–100%`)** (densidad y velocidad de saturación) y **Goteo** (cuando una zona se satura de pintura, genera chorreaduras verticales realistas).

12. **Balde de Pintura (`F`)**
    - Rellena toda el área contigua de color similar al píxel cliqueado con el color primario (clic izquierdo) o secundario (clic derecho).
    - **Tolerancia (`0%–100%`)**: controla el rango de similitud; al `100%` rellena toda la capa o toda la selección activa.

13. **Degradado (`G`)**
    - Arrastrando dibuja un degradado lineal entre el punto inicial y el final (un clic sin arrastrar aplica un degradado horizontal de lado a lado). Respeta la selección activa.
    - **Modo `Color`**: degrada del color primario al secundario (con **clic derecho** invierte el orden: secundario a primario).
    - **Modo `Transparencia`**: desvanece progresivamente la opacidad de la capa desde opaco hasta transparente (con **clic derecho** invierte de transparente a opaco).
    - **`Shift`** bloquea la dirección a horizontal o vertical.

14. **Difuminar con Dedo / Smudge (`U`)**
    - Arrastra y mezcla los colores existentes de la capa activa a medida que se desplaza el cursor (clic izquierdo o derecho).
    - Opciones: **Grosor (`1–9999 px`)** e **Intensidad (`1%–100%`)** (fuerza del arrastre y mezcla).

15. **Estampa / Clonado (`X`)**
    - **Clic derecho**: captura una muestra circular de textura de la capa activa del tamaño del grosor actual (muestra *"Estampa copiada"* en la barra inferior).
    - **Clic izquierdo / arrastrar**: estampa la textura capturada a lo largo del trazo, con una vista previa semitransparente pegada al cursor.
    - Opciones: **Grosor (`1–9999 px`)** y **Suavizado**.

---

### Líneas, Formas y Texto

16. **Línea / Curvas Bézier (`O`)**
    - Arrastrando con clic izquierdo traza una línea recta entre dos extremos (con **`Shift`**, horizontal o vertical).
    - Al soltar entra en **modo edición de curva** con 4 nodos de control (2 extremos y 2 puntos intermedios para curvarla en Bézier cúbica) más un **tirador azul** para mover toda la curva.
    - **Clic derecho + arrastrar** rota la línea/curva alrededor de su centro (con `Shift` en pasos de `15°`). Arrastrar un extremo con `Shift` la vuelve a enderezar.
    - **`Enter`**, **`Esc`** o clic fuera confirman la línea sobre la capa; **`Ctrl+Z`** la cancela si aún no se confirmó.
    - Opciones: **Grosor (`1–9999 px`)**, **Suavizado**, **Punta Inicial** y **Punta Final** (`Plana`, `Redonda`, `Flecha`, `Círculo`), y **Estilo de Trazo** (`Recta`, `Punteada Corta`, `Punteada Larga`).

17. **Insertar Formas (`H`)**
    - Arrastrando con clic izquierdo crea una forma editable con 8 tiradores de redimensionado (con **`Shift`** mantiene proporción `1:1`).
    - Mientras está activa puede moverse arrastrando desde el interior, redimensionarse desde los tiradores, rotarse con **clic derecho + arrastrar** (con `Shift` cada `15°`), y cambiar en vivo su tipo, grosor, colores, estilo o redondeado.
    - Clic fuera fija la forma en la capa; **`Esc`** o **`Delete`** la descartan sin aplicarla; **`Ctrl+C`** / **`Ctrl+X`** la copian/cortan como PNG transparente.
    - Opciones: **Grosor**, **Suavizado**, **Redondeado** (esquinas suaves), **Estilo** (`Solo Borde`, `Forma Sólida`, `Borde y Relleno` usando color primario para borde y secundario para relleno) y **12 formas**: `Rectángulo`, `Triángulo`, `Elipse`, `Chispa`, `Sol`, `Rombo`, `Nube`, `Corazón`, `Chat`, `Estrella`, `Flor` y `Mano`.

18. **Texto (`T`)**
    - **Clic simple** inicia escritura libre en ese punto; **arrastrar** crea un cuadro de texto con ajuste automático de línea. El clic izquierdo usa color primario y el derecho color secundario.
    - Mientras se edita: admite acentos/caracteres Unicode, selección de texto con mouse o `Shift + flechas`, `Ctrl+A`, `Ctrl+C`, `Ctrl+X`, `Ctrl+V`, redimensionado con 8 tiradores y desplazamiento mediante el **tirador azul superior**.
    - Los cambios de formato (fuente, tamaño, color, estilos o efectos) se aplican solo al fragmento seleccionado si hay texto resaltado, o a todo el bloque si no hay selección.
    - Clic fuera o **`Esc`** fijan el texto en la capa.
    - Opciones en barra superior: **Fuente**, **Tamaño (`1–9999 px`)**, **Negrita**, **Cursiva**, **Subrayado**, **Tachado**, **Alineación** (`Izquierda`, `Centro`, `Derecha`, `Justificar`), y **Efectos de texto** activables individualmente: **Borde** (grosor `1–200` y color), **Resplandor** (grosor `1–200` y color) y **Sombra** (grosor `1–200`, color y rueda interactiva de dirección de luz).

---

### Retoque y Utilidades

19. **Difuminar Área (`D`)**
    - Arrastrando selecciona una zona (`Área Rectangular`, `Área Elíptica` o `Área Libre / Lazo`) y muestra inmediatamente una **vista previa en vivo** del efecto sobre esa área.
    - Si ya existía una selección activa al elegir esta herramienta, aplica la vista previa directamente sobre ella.
    - Opciones: **Selección** (rectangular, libre, elíptica), **Modo** (`Pixelado` / censura por bloques o `Gaussiano` / desenfoque suave) e **Intensidad (`0%–100%`)**, ajustables en tiempo real.
    - Hacer otro clic, cambiar de herramienta o presionar **`Esc`** fija el resultado en la capa.

20. **Cuentagotas (`K`)**
    - Toma el color exacto del píxel bajo el cursor sobre la imagen compuesta.
    - **Clic izquierdo** (o arrastrar): asigna el color como **primario**.
    - **Clic derecho** (o arrastrar): asigna el color como **secundario**.
    - Muestra un anillo de vista previa junto al cursor con el color bajo el puntero.

21. **Zoom (`Z`)**
    - **Clic izquierdo**: acerca el lienzo (`×1.25`) centrado en el punto cliqueado.
    - **Clic derecho**: aleja el lienzo (`÷1.25`) centrado en el punto cliqueado.
    - **Arrastrar un rectángulo** (con clic izquierdo o derecho): encuadra y acerca exactamente el área marcada.
    - Habilita en la barra superior el selector editable de **Zoom (`10%–3000%`)**.

---

## 2. Menús de la Aplicación

### Menú Archivo
- **Nuevo (`Ctrl+N`)**: Crea una pestaña nueva eligiendo ancho/alto (`1–16384 px`, autocompletado con el tamaño del portapapeles si contiene una imagen), resolución DPI (`72`, `96`, `300`, `600` o personalizado), perfil de color (`sRGB`, `Adobe RGB`, `Display P3`, `CMYK`), fondo (`Blanco` o `Transparente`) y opción *"Establecer como predeterminado"*.
- **Abrir... (`Ctrl+O`)**: Abre proyectos `.pnn` o imágenes (`PNG`, `JPG`, `WEBP`, `GIF`, `TIFF`, `BMP`, `ICO`, `TGA`, `PPM`) mediante el explorador integrado. Advierte si la imagen supera los `50 MP`.
- **Recientes**: Lista los últimos 5 archivos abiertos y permite elegir entre **Abrir en nueva pestaña** o **Insertar en lienzo actual**.
- **Insertar... (`Ctrl+Shift+O`)**: Inserta una imagen local en el lienzo actual. Si es más grande que el lienzo, ofrece **Ajustar lienzo**, **Adaptar imagen** o **Insertar sin cambios**.
- **Insertar desde Internet... (`Ctrl+Shift+W`)**: Abre el buscador integrado de imágenes online (Wikimedia Commons, Serper/Google Images, Pexels, Unsplash, Pixabay) con paginación, filtro de PNG transparentes, eliminación opcional de fondo blanco e inserción directa al lienzo.
- **Guardar (`Ctrl+S`)** / **Guardar como... (`Ctrl+Shift+S`)**: Guarda en el archivo actual o permite elegir formato y opciones de exportación (`PNG`, `.pnn`, `JPG`, `WEBP`, `GIF`, `TIFF`, `BMP`, `ICO`, `TGA`). Si el documento tiene más de una capa, sugiere `.pnn` por defecto.
- **Imprimir... (`Ctrl+P`)**: Abre una vista previa de impresión escalada proporcionalmente a la página.
- **Exportar PDF... (`Ctrl+Shift+P`)**: Exporta la imagen compuesta a un documento `.pdf`.
- **Salir (`Ctrl+Q`)**: Cierra la aplicación solicitando confirmación si hay pestañas con cambios sin guardar.

### Menú Editar
- **Deshacer (`Ctrl+Z`)** y **Rehacer (`Ctrl+Y`)**.
- **Cortar (`Ctrl+X`)**, **Copiar (`Ctrl+C`)** y **Pegar (`Ctrl+V`)**: Funcionan tanto con texto (cuando la herramienta Texto está activa) como con selecciones de píxeles e imágenes del portapapeles del sistema (al pegar una imagen, activa automáticamente **Mover Contenido**).
- **Seleccionar Todo (`Ctrl+A`)**: Selecciona el lienzo completo y activa **Mover Contenido**.
- **Deseleccionar (`Ctrl+D`)**: Quita la selección actual (fijando antes cualquier contenido flotante).
- **Invertir Selección (`Ctrl+Shift+I`)**: Invierte el área seleccionada.
- **Eliminar Selección (`Delete`)**: Borra los píxeles dentro de la selección (o borra caracteres si se está editando texto).

### Menú Imagen
- **Cambiar Tamaño de Imagen... (`Ctrl+R`)**: Redimensiona todas las capas y la selección en píxeles o porcentaje, con opción de mantener proporciones.
- **Cambiar Tamaño de Lienzo... (`Ctrl+Shift+R`)**: Amplía o recorta el lienzo eligiendo punto de anclaje en una cuadrícula `3×3` y relleno (`Transparente` o `Blanco`).
- **Voltear Horizontalmente** y **Voltear Verticalmente**.
- **Rotar 90° a la Derecha** y **Rotar 90° a la Izquierda**.

### Menú Ajustes
Todos los ajustes con diálogo ofrecen **vista previa en tiempo real**, botones de reinicio individual (`↺`), botón *Restablecer* y se aplican sobre la selección flotante activa o sobre la capa actual:
- **Tono / Saturación... (`Ctrl+Shift+U`)**: Tono (`-180°` a `180°`), Saturación (`-100` a `100`) y Luminosidad (`-100` a `100`).
- **Brillo / Contraste... (`Ctrl+Shift+C`)**: Brillo y Contraste (`-100` a `100`).
- **Iluminación y Sombras... (`Ctrl+Shift+H`)**: Iluminaciones, Sombras, Claridad (`-100` a `100`) y Radio.
- **Exposición... (`Ctrl+Shift+E`)**: Ajuste de exposición (`-100` a `100`).
- **Temperatura y Tinte... (`Ctrl+Shift+T`)**: Calidez/frialdad (`Temperatura`) y matiz verde/magenta (`Tinte`).
- **Sepia... (`Ctrl+Shift+A`)**: Tono sepia con intensidad regulable (`0%–100%`).
- **Posterizado... (`Ctrl+Shift+Z`)**: Reduce niveles de color (`2–255`) en `Rojo`, `Verde`, `Azul` y `Alfa`, con opción de vincular canales.
- **Curvas de Color... (`Ctrl+Shift+M`)**: Editor interactivo de curva por canal (`RGB`, `Rojo`, `Verde`, `Azul`, `Luminosidad`); clic izquierdo agrega/arrastra puntos, clic derecho elimina puntos intermedios.
- **Niveles... (`Ctrl+L`)**: Histograma RGB, selección de canales, niveles de entrada (Negro, Gamma, Blanco), niveles de salida (Negro, Blanco) y botón *Automático*.
- **Nivel automático (`Ctrl+Shift+L`)**: Ajuste automático inmediato de contraste/niveles.
- **Blanco y Negro (`Ctrl+Shift+B`)**: Convierte a escala de grises inmediatamente.
- **Invertir colores (`Ctrl+I`)**: Invierte los colores (efecto negativo) inmediatamente.

### Menú Opciones
- **Preferencias de usuario...**: Configura tema (`Definido por el sistema`, `Oscuro`, `Claro`), idioma (`Español`, `English`, `Português`, `Français`, `简体中文`), cuadrícula/reglas/atajos visibles, unidad de regla (`cm`, `in`, `px`), límite de RAM del historial (`128–8192 MB`) con indicador en vivo del consumo actual, aceleración por hardware OpenGL, directorio y formato de guardado predeterminado, guardado de colores al cerrar, activación y claves API de búsqueda de imágenes online, y botón **Eliminar preferencias** (restablecimiento de fábrica).
- **Atajos de teclado...**: Tabla interactiva para cambiar el atajo de una letra de las 21 herramientas o restablecer los valores de fábrica.

### Menú Ver
- Permite mostrar u ocultar cada panel lateral (**Herramientas**, **Color**, **Capas**, **Historial**, **Color avanzado**) sin cerrar el menú entre clics, además de **Restablecer paneles** para volver a mostrar todos.

### Menú Complementos
- **Administrar complementos...**: Permite instalar paquetes de complementos en formato `.7z`, habilitar, deshabilitar o eliminar los instalados sin reiniciar el programa. Los complementos habilitados se listan debajo del separador y cuentan con aislamiento de errores y modo a prueba de fallos ante cierres inesperados (`--safe-mode`). Para desarrollar tus propios complementos, consulta la [Guía para Crear Complementos](Crear-Plugins-(ES)).

### Menú Ayuda / Acerca de
- Muestra la ventana **Acerca de pyDCE** con la versión instalada, enlaces de contacto/repositorio y créditos de íconos (en macOS agrupa también *Atajos de teclado...* dentro del menú *Ayuda*).

---

## 3. Paneles y Barras de Interfaz

- **Barra de Herramientas Superior**:
  - Accesos rápidos: *Nueva Pestaña*, *Abrir*, *Guardar*, *Cortar*, *Copiar*, *Pegar*, **Recortar a selección** y **Ajustar a la ventana**.
  - Controles contextuales que aparecen automáticamente según la herramienta activa.
- **Barra de Estado Inferior**:
  - Checks rápidos de **Cuadrícula de píxeles** (visible desde `200%` de zoom) y **Reglas**.
  - **7 botones de alineación** (izquierda, derecha, arriba, abajo, centrar horizontal, centrar vertical y centrar en ambos ejes) aplicables a selecciones, formas, líneas o transformaciones.
  - Selector editable de **Zoom (`10%–3000%`)** y botón de reinicio rápido a **`100%`**.
  - Avisos temporales (como *"Autoguardado"* o *"Estampa copiada"*), dimensiones del lienzo en píxeles y coordenadas del cursor en tiempo real.
- **Reglas Graduadas**:
  - Regla horizontal superior y vertical izquierda sincronizadas con el zoom, desplazamiento y DPI.
  - Clic izquierdo en la esquina superior izquierda cicla la unidad (`cm → in → px`); clic derecho cicla hacia atrás.
- **Panel de Colores**:
  - Muestras superpuestas de color primario y secundario con botón de intercambio, deslizador de **Alfa (`0–255`)**, paleta fija de **70 colores** (clic izquierdo = primario, clic derecho = secundario) y **21 espacios de colores guardados** (clic en espacio vacío guarda, clic en lleno carga, `Shift+Clic` reemplaza, `Ctrl+Clic` borra).
- **Panel de Color Avanzado**:
  - Cuadro 2D interactivo de espectro de color, controles numéricos y deslizadores **RGB (`0–255`)**, campo **Hexadecimal (`Hex.`)** y deslizadores **MSV/HSV** sincronizados en tiempo real con el panel principal y con el texto seleccionado.
- **Panel de Capas**:
  - Lista de capas con miniaturas sobre fondo de transparencia, nombre, porcentaje de alfa y botón de ojo para mostrar/ocultar.
  - Soporta selección múltiple, arrastrar y soltar para reordenar, doble clic para renombrar, y menú contextual (renombrar, duplicar, eliminar, ajustar opacidad `0–100%` o combinar varias capas seleccionadas).
  - Botones inferiores: *Nueva Capa*, *Subir*, *Bajar*, *Combinar* y *Eliminar*.
- **Panel de Historial**:
  - Muestra cronológicamente todas las acciones realizadas. Hacer clic en cualquier paso salta directamente a ese estado (los estados posteriores quedan atenuados hasta que se sobrescriben o rehacen). Incluye botones *Deshacer*, *Rehacer* y *Vaciar Historial*.

---

## 4. Funciones Generales

- **Trabajo con Múltiples Pestañas**: Permite abrir, crear, reordenar y cerrar varios documentos en paralelo. Hacer **doble clic en el título de una pestaña** permite renombrarla. Cambiar de pestaña confirma automáticamente ediciones pendientes (como texto, líneas o formas).
- **Instancia Única**: Abrir imágenes o archivos `.pnn` desde el explorador del sistema los carga como nuevas pestañas en la ventana ya abierta en lugar de duplicar el programa.
- **Autoguardado y Recuperación de Emergencia**: Guarda respaldos automáticos en segundo plano mientras trabajás (mostrando *"Autoguardado"* en la barra inferior). Si el programa se cierra inesperadamente, al volver a abrirlo ofrece restaurar los lienzos recuperados.
- **Navegación y Zoom Rápido**: `Ctrl + Rueda del ratón` acerca o aleja suavemente manteniendo el punto bajo el cursor; la rueda sin `Ctrl` y las barras de desplazamiento permiten recorrer el lienzo.
- **Explorador de Archivos Propio**: Incluye navegación Atrás/Adelante/Subir/Inicio, barra de ruta editable, buscador por nombre en vivo, vistas en *Iconos* (con 4 tamaños de miniatura), *Lista* y *Detalles* ordenables, accesos rápidos del sistema, **Favoritos** personalizables y opciones específicas de exportación según el formato elegido.
- **Temas e Idiomas en Vivo**: Cambio instantáneo entre tema Claro, Oscuro o del sistema, y entre los 5 idiomas disponibles (`Español`, `English`, `Português`, `Français`, `简体中文`) sin necesidad de reiniciar.
