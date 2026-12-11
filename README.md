# Hormiguero · Colegio Montessori San Isidro

Tienda web de la Comunidad de Adolescentes. Es un sitio estático: no necesita servidor ni instalación.

## Cómo usarlo
Abre `index.html` en el navegador. Para publicarlo, sube la carpeta completa a cualquier hosting estático (GitHub Pages, Netlify, etc.).

## Estructura
```
index.html              Página única; las secciones se cambian con #inicio, #productos, #p-1, #apartado...
assets/
  css/main.css          Estilos y paleta (variables en :root)
  css/noscript.css      Aviso para navegadores sin JavaScript
  js/util.js            Rutas de imágenes y funciones de apoyo
  js/main.js            Productos, áreas, vistas, apartados, perfil y favoritos
  webfonts/             Baloo 2 (500, 700, 800), tipografía de títulos
images/                 Fotos de productos y talleres, logos y hormiga SVG
```

## Dónde editar
- **Productos:** arreglo `P` al inicio de `assets/js/main.js` (nombre, precio, categoría, fotos, materiales y proceso).
- **Áreas:** arreglo `A` en el mismo archivo.
- **Contacto, horarios y redes:** vista `V.contacto` en `main.js` (hoy son textos de ejemplo).
- **Colores:** variables `--brand`, `--mus`, `--blue`, `--mag`, `--oli` al inicio de `main.css`.
- **Fotos:** reemplaza los archivos de `images/` conservando el nombre.

## Nota
Sesión, apartados y favoritos se guardan en el navegador (localStorage); no hay base de datos ni confirmación real de la tienda.
