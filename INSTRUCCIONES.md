# Visor Cartográfico Municipal · PWA (celular)

Esta carpeta contiene la aplicación web instalable. Hay que publicarla **una sola vez** en una dirección con HTTPS; después se instala en cada celular.

## Archivos
- `index.html` · el visor completo
- `manifest.webmanifest` · nombre, colores e iconos de la app
- `sw.js` · guarda la aplicación y las librerías para abrirla sin conexión
- `icons/` · iconos (logo SL)
- `.nojekyll` · evita que GitHub Pages altere los archivos

## Publicar gratis en GitHub Pages
1. Crea una cuenta en github.com y un repositorio nuevo (por ejemplo `visor-municipal`).
2. Sube **todo el contenido de esta carpeta** (incluida la carpeta `icons` y el archivo `.nojekyll`). Si no se ve `.nojekyll`, créalo vacío con "Add file → Create new file".
3. En el repositorio: Settings → Pages → "Deploy from a branch" → rama `main`, carpeta `/ (root)` → Save.
4. En 1 o 2 minutos aparece la dirección: `https://TU_USUARIO.github.io/visor-municipal/`

> Aviso: en un repositorio público cualquiera podría ver el código del visor y el membrete, pero **no** tus capas catastrales: esas se cargan desde el celular y no se suben a ningún servidor. Si prefieres que no sea público, usa el servidor de la municipalidad o Netlify con contraseña.

## Otras opciones de publicación
- **Netlify Drop** (app.netlify.com/drop): arrastra la carpeta y entrega una dirección HTTPS al instante.
- **Servidor de la municipalidad:** copia la carpeta a cualquier servidor web con HTTPS.
La PWA no funciona abriendo el `index.html` directamente ni con `http://` simple (excepto `localhost`).

## Instalar en Android
1. Abre la dirección en **Chrome**.
2. Menú ⋮ → **Instalar aplicación** (o "Agregar a la pantalla principal").
3. Aparece el icono SL; se abre a pantalla completa. También hay un botón "Instalar aplicación" dentro del menú del visor, en Créditos.

## Uso en el celular
- **☰** abre el menú; **✕** lo cierra. Al tocar un predio, sus atributos aparecen en el menú.
- **📍** activa tu ubicación GPS (pide permiso la primera vez). En el menú, "Mi ubicación" permite capturar tu posición como punto.
- Medición y captura: durante la herramienta aparece arriba una barra con Deshacer, Terminar y Cancelar.
- **Informe predial:** se abre en otra pestaña y se imprime; elige "Guardar como PDF" y luego compártelo.

## Actualizaciones
Cuando cambies `index.html` en el repositorio, el celular recibe la versión nueva al abrir la app con internet. Si algún día no se actualiza, cambia el número en `sw.js` (`const CACHE = "visor-municipal-v3.0.0"`).

## Datos guardados
Las capas guardadas viven en el almacenamiento del navegador de ese celular. Si se borran los datos de Chrome para el sitio, se pierden.
