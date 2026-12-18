# Urakani Sushi: rediseño web

Sitio estático de dos páginas, listo para subir a GitHub.

- `index.html`: inicio
- `carta.html`: carta completa con carrito y envío por WhatsApp
- `support.js`: motor que hace funcionar las páginas (carrito, carrusel, menú móvil). No lo borres.
- `assets/`: fotos, logo y tipografía

## Probar en tu computadora
Desde esta carpeta: `python3 -m http.server 8000` y abre http://localhost:8000
(No abras los archivos con doble clic: el navegador bloquea parte de los recursos.)

## Publicar con GitHub Pages
1. Crea un repositorio y sube todo el contenido de esta carpeta a la raíz.
2. Settings > Pages > Deploy from a branch > `main` / `(root)`.
3. En unos minutos queda en `https://TU-USUARIO.github.io/NOMBRE-DEL-REPO/`.

## Antes de publicar de verdad
- **Tipografía Skybold Demo** (`assets/*.otf`, títulos): es de uso personal. Para un sitio comercial hace falta la licencia en limitype.com.
- Los textos de la carta, precios y el número de WhatsApp (50258259205) están escritos dentro de los HTML.
- Poppins se carga desde Google Fonts, así que necesita internet.
- Es un diseño: el pedido de la carta y el del inicio son independientes.
