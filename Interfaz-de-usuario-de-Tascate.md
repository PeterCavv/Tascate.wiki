# Diseño de Interfaz

La interfaz de usuario de la aplicación **_Tascate_** ha sido diseñada íntegramente en **Figma** y con la asistencia de la librería **PrimeVue**, centrándose en crear una experiencia atractiva, accesible y coherente con la temática de la aplicación: descubrir, valorar, compartir y reservar tascas (bares) de forma social e intuitiva.

![image](https://github.com/user-attachments/assets/cd8de344-6aa9-4d92-9a26-f51b0c033168)

El diseño busca transmitir una estética **moderna**, **cercana** y **gastronómica**, apelando a un público joven, dinámico y socialmente activo.

## Características del Diseño

**El diseño sigue una línea visual coherente, atractiva y funcional.** Todas las vistas están pensadas para ser intuitivas, fácilmente navegables y adaptadas a distintos dispositivos.

### Paleta de Colores

Se ha seleccionado una paleta que evoca calidez, elegancia y cercanía:

* **Color Primario:** #dc2626 – transmite sofisticación y vínculo con la cultura de la tasca.
* **Color Hover:** #b91c1c – aporta frescura y contraste visual.
* **Fondo Claro:** #fecaca – genera una lectura cómoda y agradable.
* **Texto y Iconografía:** Negro suave y grises – mantienen contraste sin ser agresivos.

### Tipografía

Se emplea una fuente sans-serif moderna, **Poppins**, por su excelente legibilidad en pantallas:

* **Títulos grandes** (`24–32px`, bold).
* **Subtítulos y secciones** (`18–20px`, semibold).
* **Texto de cuerpo** (`14–16px`, regular).
* **Ayudas o notas** (`12px`, light o italic).

### Componentes UI

Los elementos principales son:

* **InputText** – Para entradas de texto simples. Personalizado con bordes redondeados y padding amigable.
* **Calendar** – Usado para seleccionar fechas. Estilo acorde a la interfaz, colores de selección adaptados.
* **Dropdown** – Listas desplegables limpias, con iconografía y tamaño ajustado al diseño.
* **Checkbox** – Cuadros de selección con feedback visual en hover y focus.
* **Button** – Botones con color principal, bordes redondeados y efectos *hover/active* según Figma.
* **Card** – Contenedor para mostrar bloques de contenido como las tascas. Usa sombras suaves y padding generoso.
* **Select** y **MultiSelect** – Para selección individual o múltiple. Iconos, espaciado y tipografía uniformes.
* **InputNumber** – Campos numéricos para cantidad, aforo, etc.
* **InputMask** – Para formatos de entrada específicos como teléfono, DNI, etc.
* **Password** – Campo seguro con indicadores de fortaleza visualmente alineados.
* **RadioButton** – Alternativas exclusivas con estilo moderno.
* **Textarea** – Campos de texto largos con redimensionamiento controlado.
* **DataTable** – Para mostrar listas o reservas. Colores de fila y encabezados personalizables.
* **Accordion** – Para desplegar contenido adicional sin recargar visualmente la interfaz.
* **Dialog** – Ventanas modales con borde redondeado y fondo translúcido.
* **Toast** – Notificaciones emergentes, con color según el tipo (éxito, error, info).
*  **ProgressBar** y **ProgressSpinner** – Indicadores visuales adaptados al color principal.
* **Avatar** – Para mostrar usuarios o imágenes de perfil con estilo circular.


## Diseño Responsivo

El diseño se adapta a todos los dispositivos gracias a su planteamiento mobile-first. Se incluyen maquetas específicas para:

* **Desktop (≥1024px)**
* **Tablet (768–1023px)**
* **Móvil (≤767px)**

# Estándar para implementación del diseño

Para mantener coherencia entre diseño y desarrollo, se aplicarán las siguientes reglas:

* **Los colores y tipografías se gestionarán mediante tokens o variables globales en el frontend.**
* **El espaciado y tamaños deben replicar las unidades establecidas en Figma.**
* **Cualquier modificación sobre el diseño debe ser validada por el equipo antes de implementarse.**






