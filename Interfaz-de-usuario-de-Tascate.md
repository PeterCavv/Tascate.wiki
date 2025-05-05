# Diseño de Interfaz

La interfaz de usuario de la aplicación **_Tascate_** ha sido diseñada íntegramente en **Figma**, centrándose en crear una experiencia atractiva, accesible y coherente con la temática de la aplicación: descubrir, valorar, compartir y reservar tascas (bares) de forma social e intuitiva.

![image](https://github.com/user-attachments/assets/cd8de344-6aa9-4d92-9a26-f51b0c033168)

El diseño busca transmitir una estética **moderna**, **cercana** y **gastronómica**, apelando a un público joven, dinámico y socialmente activo.

## Características del Diseño

**El diseño sigue una línea visual coherente, atractiva y funcional.** Todas las vistas están pensadas para ser intuitivas, fácilmente navegables y adaptadas a distintos dispositivos.

### Paleta de Colores

Se ha seleccionado una paleta que evoca calidez, elegancia y cercanía:

* **Color Primario:** Vino tinto / burdeos – transmite sofisticación y vínculo con la cultura de la tasca.
* **Color Secundario:** Verde oliva – aporta frescura y contraste visual.
* **Fondo Claro:** Beige cálido – genera una lectura cómoda y agradable.
* **Texto y Iconografía:** Negro suave y grises – mantienen contraste sin ser agresivos.

### Tipografía

Se emplea una fuente sans-serif moderna, **Poppins**, por su excelente legibilidad en pantallas:

* **Títulos grandes** (`24–32px`, bold).
* **Subtítulos y secciones** (`18–20px`, semibold).
* **Texto de cuerpo** (`14–16px`, regular).
* **Ayudas o notas** (`12px`, light o italic).

### Componentes UI

Los elementos principales diseñados en Figma son:

* **Botones:**
  * Bordes redondeados y colores sólidos.
  * Estados visuales definidos (hover, focus, disabled).
* **Tarjetas de tasca:**
  * Imagen, valoración, descripción corta y botón CTA.
  * Sombra sutil y espaciado armonioso.
* **Inputs de formulario:**
  * Etiquetas flotantes y validación en tiempo real.
  * Indicadores de error y confirmación.
* **Navbar y Footer:**
  * Menú superior fijo, navegación clara.
  * Footer simple con enlaces rápidos y branding.

### Disposición y Navegación

El diseño considera un flujo claro de navegación:

* **Inicio:**
  * Carrusel superior con tascas destacadas.
  * Listado vertical con filtros.
* **Detalle de tasca:**
  * Imagen destacada grande.
  * Información clara, CTA visible, secciones accesibles.
* **Reserva paso a paso:**
  * Proceso dividido en pasos (wizard).
  * Confirmación visual tras cada selección.

## Diseño Responsivo

El diseño se adapta a todos los dispositivos gracias a su planteamiento mobile-first. En Figma se incluyen maquetas específicas para:

* **Desktop (≥1024px)**
* **Tablet (768–1023px)**
* **Móvil (≤767px)**

En dispositivos móviles se prioriza:

* Menús simplificados.
* Botones grandes y accesibles.
* Flujo lineal y centrado en la interacción con el pulgar.

# Estándar para implementación del diseño

Para mantener coherencia entre diseño y desarrollo, se aplicarán las siguientes reglas:

* **Los colores y tipografías se gestionarán mediante tokens o variables globales en el frontend.**
* **El espaciado y tamaños deben replicar las unidades establecidas en Figma.**
* **Cualquier modificación sobre el diseño debe ser validada por el equipo antes de implementarse.**






