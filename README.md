# Droguería Tierra de Oro

Página informativa y catálogo de ejemplo hechos con Vue 3 y Vite. No utiliza base de datos ni requiere servidor de backend.

## Iniciar el proyecto

```bash
npm install
npm run dev
```

Vite mostrará la dirección local para abrir la página en el navegador.

## Compilar para publicar

```bash
npm run build
npm run preview
```

El sitio generado queda en `dist/` y se puede publicar en un hosting estático.

## Cambiar las fotos y productos

Los productos de muestra y sus imágenes se configuran en `src/App.vue`. Las imágenes actuales son ilustrativas; puedes reemplazar sus direcciones por fotos propias. Para guardar las fotos en este proyecto, ponlas en `public/images/` y usa rutas como `/images/mi-producto.jpg`.

El catálogo no muestra precios ni promete disponibilidad: cada botón invita a consultar por WhatsApp.

La sección de información incluye textos provisionales para historia, promociones, domicilios y horario. Confirma y reemplaza esos datos antes de publicar la página.
