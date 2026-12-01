# BOM y DOM con JavaScript

Veinte páginas interactivas con **JavaScript sin librerías** para trabajar con el entorno del navegador: el BOM (`window`, `navigator`, `location`, `history`, almacenamiento y temporizadores) y el DOM (selección, recorrido, creación y modificación de nodos, eventos y formularios). Cada página tiene su propio archivo JavaScript y se abre directamente en el navegador.

## Contenido

| Bloque | Páginas | Qué trabaja |
|---|---|---|
| `bom/` | B1 a B10 | Idioma, estado de red y dimensiones de pantalla; diálogos; partes de la URL y parámetros; temporizadores; `localStorage` y `sessionStorage`; historial y evento `popstate`; `matchMedia`; medición de tiempos con `performance`; portapapeles |
| `dom/` | D1 a D10 | Selección de nodos; colecciones vivas y estáticas; creación y eliminación de elementos; delegación de eventos; recorrido recursivo del árbol; formularios; lista de tareas persistente |

## Cómo ejecutarlo

```bash
git clone https://github.com/Pitiyankee/javascript-bom-dom-ejercicios.git
```

Abre `index.html` en el navegador (o la carpeta en WebStorm y lanza `index.html`). Los ejercicios de BOM muestran su resultado en la consola (F12). El portapapeles (B10) necesita un contexto seguro: `localhost` o `https`.

## Estructura

```
index.html        Índice de todas las páginas
bom/              b01.html ... b10.html, cada una con su archivo b01.js ... b10.js
dom/              d01.html ... d10.html, cada una con su archivo d01.js ... d10.js
css/estilos.css   Estilos compartidos
```

## Autor

Pedro Bandes · [@Pitiyankee](https://github.com/Pitiyankee) · [LinkedIn](https://www.linkedin.com/in/pedrobandesduran)
