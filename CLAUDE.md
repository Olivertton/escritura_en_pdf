# escritura_en_pdf

Lector y anotador de PDFs sin conexión (PWA), con sección Practicar (alemán e italiano). Base de datos local: IndexedDB `lector-pdf`.

## No leer enteros
- `app.js`: minificado y generado. No se edita.
- `src/app.src.js`: unas 56.000 líneas, incluye librerías como pdf.js. Busca con `grep` y lee solo el tramo necesario. El curso empieza en `// ===== Curso`.
- Fuentes, `.wasm` y `pdf.worker.js`: de terceros.

## Dónde está cada cosa
| Tema | Archivo |
|---|---|
| Código de la app | `src/app.src.js` |
| Estilos | `app.css` |
| Lecciones y conversaciones de alemán | `src/curso-de.mjs` (genera `curso-de.json`) |
| Lecciones y conversaciones de italiano | `src/curso-it.mjs` (genera `curso-it.json`) |
| Bancos de ejercicios | `banco-*.json` |

## Al cambiar código
- Tras editar `src/app.src.js`: `npx esbuild src/app.src.js --minify --format=esm --target=es2022 --outfile=app.js`
- Tras editar el curso: `node src/curso-de.mjs` o `node src/curso-it.mjs` (validan y generan).
- Para publicar, sube `VERSION` en `sw.js` y `version.txt`. Los archivos nuevos van en `CORE` de `sw.js`.
