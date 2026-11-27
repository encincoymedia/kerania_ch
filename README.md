# Kerania AG — web estática

Sitio local de Kerania AG, con contenido activo en alemán. Las URL de sus 20 páginas se mantienen. No requiere dependencias, frameworks ni compilación.

## Vista previa local

Desde la raíz del proyecto:

```sh
python3 -m http.server 8765 --bind 127.0.0.1
```

Abrir `http://127.0.0.1:8765/`.

## Organización

- `assets/css/`: estilos compartidos y estilos de las páginas.
- `assets/js/`: interacciones; `servicios.js` es común a los cuatro servicios.
- `assets/img/`: imágenes generales, proyectos, servicios y logotipos.
- `contacto/`, `nosotros/`, `servicios/`, `proyectos/`: páginas en sus rutas originales.
- `archivo/`: originales, copias históricas y duplicados conservados; no son páginas activas.
- `docs/`: informe, registro de movimientos y resultados de verificación.

Los recursos se enlazan desde cada documento; las imágenes de las galerías se resuelven con la base de página conservada en `assets/js/proyectos.js`. No cambiar las URL de las páginas para reorganizar archivos.

El maestro `Imagenes/logos_clientes/nuevos logos.ai` permanece en su ruta original por la regla existente de `.gitignore`.

## Informe de organización

Consultar [el informe completo](docs/ORGANIZACION.md) y [el registro de recursos](docs/organizacion-recursos.json), que incluyen la copia de seguridad externa verificada, los 263 movimientos, las 565 sustituciones de URL y las comprobaciones realizadas.

El repositorio tenía previamente un remoto de Kerania España. Se ha dejado intacto: este trabajo corresponde exclusivamente a Kerania AG y no autoriza ninguna publicación ni operación remota.
