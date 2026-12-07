# Mi Plan de Riqueza — PWA

## Publicar en GitHub Pages
1. Descomprime este ZIP.
2. Sube **todo el contenido** de esta carpeta al repositorio de GitHub (no solo `index.html`).
3. Mantén `index.html`, `manifest.json` y `sw.js` en la raíz del repositorio.
4. En GitHub: Settings → Pages → configura la rama y la carpeta raíz (`/(root)`).
5. Abre la URL HTTPS de GitHub Pages. En Android, usa Chrome → menú → Instalar app / Agregar a pantalla principal. En iPhone, Safari → Compartir → Agregar a inicio.

## Datos
Se conservó el contenido y la lógica de la aplicación original. Los datos continúan guardándose localmente en el dispositivo mediante `localStorage` (clave `mpr1` y preferencia de bienvenida `mpr_w`); no se migran ni se envían a un servidor. Si ya usabas la versión anterior en el mismo navegador y mismo origen, los datos deberían seguir disponibles. Si cambia el dominio/origen o se instala como un contexto de almacenamiento distinto, exporta o conserva una copia antes de cambiar.

## Nota de funcionamiento
El modo PWA y la estructura offline están configurados. La lectura de PDF sigue dependiendo de PDF.js desde CDN, tal como en el HTML original; por tanto, la primera carga de esa biblioteca requiere conexión a Internet.
