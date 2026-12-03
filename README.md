# Hijos del Mar · Sitio web

Sitio estático publicado en GitHub Pages (hijosdelmar.com.ar).

- `index.html` + `styles.css`: página principal.
- `carta.html`: carta digital (la del QR).
- `img/`: fotos del lugar que usa la página principal.
- `fotos/`: fotos de los platos de la carta.

## Editar la carta
Todo está en el bloque `MENU_DATA` al final de `carta.html`. Cada plato es:

    ["Nombre", "Descripción", precio, "foto.webp"]

- La descripción puede ir vacía: `""`.
- Precio `null` muestra "Consultar".
- La foto es opcional: subila a la carpeta `fotos/` y escribí solo el nombre del archivo. Si no tiene foto, se deja con tres campos.
