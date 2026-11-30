# Semillero Tsáchila — Escuela de Fútbol

## Descripción
Sitio web desarrollado como parte de la práctica de laboratorio N.° 3
"Aplicación de estilos y propiedades CSS" de la asignatura Fundamentos de Sistemas Web
(Universidad de las Fuerzas Armadas ESPE, sede Santo Domingo, NRC 32802, PAO 202651).

Presenta una escuela de fútbol formativo **ficticia** de la provincia de Santo Domingo de los
Tsáchilas, Ecuador. La estructura está escrita en HTML5 y toda la presentación visual se define en
una única hoja de estilos externa (`css/estilos.css`), sin estilos en línea ni internos.

## Tecnologías utilizadas
- HTML5
- CSS3
- Git
- GitHub

## Funcionalidades
- Encabezado con imagen de fondo, escudo y menú de navegación interna.
- Presentación de la escuela y lista de valores (sección Nosotros).
- Catálogo de categorías por edad en tarjetas.
- Tabla de horarios y mensualidades.
- Galería de seis imágenes con efecto al pasar el cursor.
- Sección Torneos "Copa Semillero Tsáchila" (reto de la práctica).
- Formulario de contacto (sin envío a servidor) y enlaces externos de interés.

## Contenidos CSS aplicados
| Tema | Dónde se aplica |
|---|---|
| Selectores universal, de etiqueta, de clase, de ID y agrupado | `*`, `p`, `.destacado`, `#nosotros`, `h1, h2, h3` |
| Combinadores descendiente, hijo directo, hermano adyacente y hermanos generales | `section p`, `nav > a`, `h2 + p`, `h2 ~ p` |
| Pseudoclases | `:hover`, `:active`, `:focus`, `:first-child`, `:last-child`, `:nth-child()` |
| Colores | nombres, HEX, RGB, RGBA y HSL |
| Fuentes y texto | `font-family`, `font-size`, `font-weight`, `font-style`, `text-align`, `text-decoration`, `text-transform`, `line-height`, `letter-spacing`, `word-spacing` |
| Fondos | `background-color`, `background-image`, `background-repeat`, `background-position`, `background-size`, `background-attachment`, `opacity` |
| Bordes y márgenes | estilos `solid`, `dashed`, `dotted`, `double`, `groove`, `ridge`, `outset`, `inset`; `border-radius`; bordes individuales; márgenes abreviados, `auto` y negativos |
| Padding y dimensiones | `padding` individual y abreviado, `width`, `height`, `min-*`, `max-*` en `px`, `%` y `vw` |

## Estructura del proyecto
```
practica-css-manfred-armijos/
├── index.html
├── css/
│   └── estilos.css
├── imagenes/
│   ├── logo.png
│   ├── fondo.jpg
│   ├── imagen1.jpg … imagen6.jpg
│   ├── equipo.jpg, balones.jpg
│   └── torneo1.jpg, torneo2.jpg
└── README.md
```

## Ramas del repositorio
| Rama | Propósito |
|---|---|
| `main` | Versión estable publicada |
| `despliegue` | Versión validada lista para publicar |
| `desarrollo` | Integración de las funcionalidades |
| `funcionalidad-inicio` | Encabezado, navegación y sección Nosotros |
| `funcionalidad-servicios` | Categorías, tabla y galería |
| `funcionalidad-contacto` | Formulario, enlaces externos y pie de página |
| `funcionalidad-reto` | Sección Torneos (reto) |
| `documentacion-readme` | Este archivo |

## Créditos de las imágenes
Fotografías de [Pixabay](https://pixabay.com/es/) bajo la licencia de contenido de Pixabay
(uso libre, sin atribución obligatoria), recortadas y redimensionadas para el sitio.
Identificadores: 1867992 (fondo), 7056003, 3715878, 3811969, 613199, 7392838, 3891579 (galería),
3451408 (equipo), 8049598 (balones), 1335389 y 4695870 (torneos).
El escudo (`logo.png`) es de elaboración propia.

## Autor
Manfred Armijos — Ingeniería en Tecnologías de la Información, ESPE.
