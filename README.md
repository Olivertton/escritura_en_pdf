# escritura_en_pdf

Lector y anotador de PDFs offline (PWA) con sección Practicar (alemán e italiano).

- `app.js` es el archivo que sirve la web (minificado).
- `src/app.src.js` es la misma app en formato legible. Para regenerar `app.js` tras editarla:
  `npx esbuild src/app.src.js --minify --format=esm --target=es2022 --outfile=app.js`
- Al publicar una versión, sube `VERSION` en `sw.js` y `version.txt` para que la tablet descargue lo nuevo.
- `src/curso-de.mjs` contiene las lecciones y conversaciones de alemán. `node src/curso-de.mjs` las valida y genera `curso-de.json`.
