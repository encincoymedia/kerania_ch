# Organización local de Kerania AG

Fecha: 9 de noviembre de 2026. Proyecto: `/Users/jesusdelgado/Documents/Kerania AG nueva web`.

Se han organizado los recursos de las 20 páginas activas conservando sus URL, idioma alemán, contenido, diseño, tamaños de logotipo y funcionamiento. No se han instalado dependencias ni incorporado frameworks o compilación.

## Copia de seguridad íntegra

- Archivo: `/Users/jesusdelgado/Documents/Copias de seguridad Kerania AG/kerania-ag-antes-organizacion-20261109-133516.tar.gz`
- Tamaño: 224,743,887 bytes (214.3 MiB).
- Archivos verificados individualmente mediante SHA-256: **890**, incluido `.git/`.
- SHA-256 del archivo comprimido: `2518adc1dff2fbd16b70e65cb907d0e79a136c75f2d0571e75609686a370d552`.
- Se creó y verificó antes de mover o editar archivos del proyecto.

## Estructura definitiva

```text
Kerania AG nueva web/
├── index.html
├── README.md
├── assets/
│   ├── css/                         # 10 hojas; declaraciones y responsive conservados
│   │   ├── acabados-detalles-especiales.css
│   │   ├── contacto.css
│   │   ├── detalle.css
│   │   ├── instalaciones-revestimientos.css
│   │   ├── nosotros.css
│   │   ├── proyectos-servicios.css
│   │   ├── proyectos.css
│   │   ├── reformas-construccion.css
│   │   ├── styles.css
│   │   ├── subcontratacion-mantenimiento.css
│   ├── js/                          # 7 scripts activos
│   │   ├── contacto.js
│   │   ├── inicio.js
│   │   ├── navegacion.js
│   │   ├── nosotros.js
│   │   ├── proyectos-servicios.js
│   │   ├── proyectos.js
│   │   ├── servicios.js
│   └── img/                         # 108 recursos; originales sin recomprimir
│       ├── generales/
│       ├── logos/
│       │   ├── clientes/
│       │   └── kerania/
│       ├── proyectos/
│       │   ├── banos/
│       │   ├── exteriores/
│       │   ├── fachadas/
│       │   ├── reparaciones-acabados-especiales/
│       │   ├── revestimientos/
│       │   └── suelos/
│       └── servicios/
│           └── instalaciones-revestimientos/
├── contacto/index.html
├── nosotros/index.html
├── servicios/                       # 4 páginas en sus URL originales
├── proyectos/                       # Índice y 12 fichas/galerías, mismas URL
├── archivo/                         # 138 originales conservados
│   ├── copias-anteriores/
│   ├── duplicados/
│   ├── legado-espana/
│   ├── metadatos-sistema/
│   ├── originales-diseno/
│   └── recursos-sin-referencia/
├── Imagenes/logos_clientes/nuevos logos.ai
├── docs/
│   ├── ORGANIZACION.md
│   └── organizacion-recursos.json
├── .gitignore                      # Sin cambios
└── .git/                           # Sin cambios
```

No se han creado directorios vacíos de fuentes o iconos: no había fuentes locales ni recursos que necesitaran esas categorías. Inter sigue cargándose desde Google Fonts. Los SVG de mapas que no tienen referencias activas están conservados en el archivo; el mapa mostrado por la web mantiene su SVG integrado en el HTML.

## Archivos movidos y rutas actualizadas

- **263 archivos movidos**; ningún archivo original eliminado.
- **565 sustituciones de URL** en **23 archivos de código**: 20 HTML, una hoja CSS y dos JavaScript.
- `styles.css` → `assets/css/styles.css` y hojas de cada página → `assets/css/`.
- `script.js` → `assets/js/inicio.js`; `navigation.js` → `assets/js/navegacion.js`.
- Scripts de contacto, nosotros y proyectos → `assets/js/`.
- Los cuatro scripts de servicios tenían exactamente el mismo SHA-256. Las cuatro páginas cargan ahora `assets/js/servicios.js`; las tres copias adicionales se conservan en `archivo/duplicados/`.
- Imágenes de la web → `assets/img/`, agrupadas por uso, categoría de proyecto, servicio o logotipo.
- Se mantienen los nombres de archivo cuando son relevantes para selectores CSS o para evitar cambios innecesarios. Las carpetas activas nuevas usan nombres sin espacios ni tildes, y los nombres Unicode que permanecen están normalizados en NFC.
- Los enlaces de navegación y las URL de las páginas no han cambiado. Las rutas de galerías se calculan respecto de su base de página original, aunque el archivo JavaScript se haya movido.
- Se han corregido las rutas `url(...)` de CSS y las rutas locales de las galerías y precarga de JavaScript.
- Canonical, hreflang, títulos, descripciones y navegación se compararon con los originales en las 20 páginas. Solo se actualizaron las URL de recursos trasladados, incluidas las imágenes de metadatos cuando era necesario.

El registro completo está en [organizacion-recursos.json](organizacion-recursos.json): `moves` enumera cada origen, destino, recurso canónico y hashes; `url_replacements` enumera cada sustitución de ruta.

## Duplicados y conservación

La auditoría encontró **60 grupos de archivos idénticos**, con **72 copias adicionales**, calculados por SHA-256. Se centraliza el recurso utilizado y las copias adicionales permanecen en `archivo/duplicados/`; no se borran automáticamente.

Había **125 recursos multimedia sin referencias activas detectadas**. No se interpreta esa ausencia como autorización para eliminarlos: todos se conservan, ya sea en el archivo, como duplicados o en su ubicación protegida por `.gitignore`.

Distribución del archivo:

| Categoría | Archivos |
| --- | ---: |
| `copias-anteriores/` | 2 |
| `duplicados/` | 72 |
| `legado-espana/` | 5 |
| `metadatos-sistema/` | 5 |
| `originales-diseno/` | 2 |
| `recursos-sin-referencia/` | 52 |

Elementos conservados de forma expresa:

- `Imagenes/logos_clientes/nuevos logos.ai`: su ruta está citada literalmente en `.gitignore`; moverlo alteraría el efecto de una configuración Git que se ha preservado.
- Dos copias históricas previas a SEO: guardadas sin modificar sus bytes en `archivo/copias-anteriores/`.
- Originales `.ai`, fotografías alternativas, versiones JPG/PNG anteriores a WebP, logotipos retirados y mapas de Comunidad Valenciana: conservados fuera de los recursos activos. Son material que ya existía en esta carpeta; no se ha importado contenido del proyecto de España.
- Cinco `.DS_Store`: conservados en `archivo/metadatos-sistema/`.
- Reglas CSS y controladores JavaScript de posible uso futuro: sin eliminación ni refactorización de comportamiento.

La lista exacta de duplicados y de candidatos sin uso está en `duplicates` y `conserved_without_detected_active_references` del registro JSON.

## Comprobaciones y resultados

| Comprobación | Resultado |
| --- | --- |
| Páginas HTML activas | 20/20 conservadas, abiertas en navegador y servidas por HTTP |
| Referencias locales analizadas tras los cambios | 1.269; ninguna inexistente |
| Enlaces a identificadores de sección | 69; todos resuelven |
| HTTP local de páginas y recursos únicos | 144/144 con estado 200 y tamaño esperado |
| Rutas con mayúsculas/minúsculas | Coincidencia exacta con el inventario, normalizando solo Unicode NFC |
| Sintaxis JavaScript | 7/7 scripts activos correctos con `node --check` |
| JSON-LD | Sin errores de sintaxis |
| Navegación y metadatos SEO conservados | 20/20 comparados contra la copia original |
| Imágenes rotas observadas en navegador | Ninguna en las 20 páginas |
| Estilos y medidas antes/después en escritorio | 20/20 coinciden con tolerancia de 0,01 px |
| Responsive antes/después | Portada y servicio a 390 × 844: medidas y tipografía coincidentes |
| Capturas antes/después | 8 pares: 6 de escritorio y 2 de móvil |
| Consola de navegador consultada al terminar | Sin errores registrados |
| Integridad de originales | Todos conservados; solo cambios de URL en el código afectado |
| `.git/` y `.gitignore` | Mismo contenido byte a byte que antes de la reorganización |

Interacciones probadas en el navegador:

- Las seis galerías locales: imagen siguiente, anterior y selección de miniatura, con contador actualizado.
- Filtro de referencias: selección de Bäder y visualización de una única tarjeta correspondiente.
- Visor de referencias: apertura, siguiente imagen y cierre, conservando el historial y las rutas.
- Menú de servicios en escritorio y navegación real a una página de servicio.
- Acordeones de preguntas de servicios: solo una respuesta abierta; botón de vuelta al inicio.
- Menús móviles de portada, servicios, proyectos, contacto y nosotros: apertura y cierre con Escape.
- Filtro de proyectos de la portada y selección/deselección de Zürich en el mapa.
- Preguntas frecuentes de la portada.
- Formulario: seis campos obligatorios marcados al intentar enviarlo vacío y rechazo de una dirección de correo inválida. No se realizó ningún envío de correo.

Las capturas y las mediciones están en `/Users/jesusdelgado/.codex/visualizations/2026/11/09/01a1c042-dfd2-7660-890a-cb14b2c63e8b`. Las animaciones existentes se mantuvieron activas: las capturas pueden corresponder a instantes diferentes de una transición o del carrusel; no se afirma identidad píxel a píxel.

## Observaciones pendientes y límites

1. **Remoto Git de España preexistente.** `origin` apunta a `https://github.com/encincoymedia/Kerania_spain.git`. Se inspeccionó únicamente de forma local y se dejó intacto. No es un destino de publicación configurado ni validado para Kerania AG. No se ejecutaron operaciones remotas, commits, push, init, creación de ramas, cambios de workflows ni de hosting.
2. **Copias históricas.** El HTML antiguo en `archivo/copias-anteriores/` es una instantánea de trabajo en español, no una versión de idioma activa. Ya tenía 53 referencias locales inexistentes antes de la tarea. Se conserva tal cual y no se presenta como una página funcional del sitio activo.
3. **Dependencias externas existentes.** Google Fonts, imágenes de Unsplash en seis fichas heredadas y el mapa de contacto conservan sus URL originales. La batería HTTP exhaustiva comprueba los recursos locales; no certifica disponibilidad futura de servicios externos.
4. **Formulario existente por correo.** Mantiene `mailto:info@kerania.ch` y requiere un cliente de correo. Se verificó su validación local; no existe un backend de envío que se haya creado o cambiado aquí.
5. **Código conservado por prudencia.** `assets/js/proyectos-servicios.js` contiene un controlador de filtros, aunque las cuatro secciones actuales de servicios no tienen botones `data-filter`. Se conserva; eliminarlo sería una decisión funcional adicional.
6. **Sin incidencias pendientes de rutas en el sitio activo.** No se han detectado errores locales nuevos. No se realizó una batería exhaustiva de todos los gestos táctiles, estados de animación o resoluciones posibles; se comprobaron los flujos y tamaños documentados.

## Mantenimiento

Servir siempre desde la raíz con un servidor estático; por ejemplo:

```sh
python3 -m http.server 8765 --bind 127.0.0.1
```

Abrir `http://127.0.0.1:8765/`. Las páginas no necesitan instalación ni compilación. Conservar las URL de `contacto/`, `nosotros/`, `servicios/` y `proyectos/`; añadir nuevos recursos en `assets/` y comprobar las rutas relativas desde cada página. `archivo/` conserva originales y material histórico, y no debe utilizarse como catálogo de recursos activos.
