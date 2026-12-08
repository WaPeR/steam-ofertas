# Ofertas de Steam Ucrania

Web personal para consultar las ofertas de la tienda oficial de Steam en Ucrania. Es una página estática (HTML, CSS y JavaScript) publicada en GitHub Pages y actualizada automáticamente cada día.

## Región y divisa

- Región única: Ucrania.
- Precios nativos en grivnas ucranianas (UAH); no se convierten desde otra divisa.
- El equivalente en EUR es orientativo y usa el tipo de cambio oficial del Banco Nacional de Ucrania. No incluye comisiones.

## Cómo funciona

1. `scripts/actualizar_ofertas.py` consulta la búsqueda de ofertas de Steam (`store.steampowered.com/search`) para Ucrania con `cc=ua`.
2. Conserva únicamente juegos con un descuento de al menos el 50 % y guarda `data/ofertas-ua.json`.
3. Cada día, GitHub Actions ejecuta el script, hace commit de los datos y publica `index.html`, `assets/` y `data/ofertas-ua.json` en GitHub Pages.

En la web puedes buscar por nombre, elegir el descuento mínimo (50, 60, 70, 80 o 90 %) y ordenar por mayor descuento, precio o nombre.

## Estructura

| Archivo | Descripción |
| --- | --- |
| `index.html` | Página única con los filtros y la rejilla de ofertas |
| `assets/app.js` | Carga y valida el JSON, filtra, ordena, pagina y convierte a EUR |
| `assets/style.css` | Estilos (tema oscuro) |
| `assets/banner.svg` | Cabecera decorativa (etiquetas de precio) |
| `assets/favicon.svg` | Icono de la pestaña |
| `scripts/actualizar_ofertas.py` | Scraper de Steam y generación del JSON |
| `scripts/probar_steam_uah.py` | Diagnóstico de precios UAH para unos AppIDs concretos |
| `.github/workflows/actualizar-ofertas.yml` | Actualización diaria y despliegue en GitHub Pages |
| `data/ofertas-ua.json` | Datos publicados |

## Formato de los datos

`data/ofertas-ua.json` se publica minificado. Cada oferta es un array de cinco posiciones para que el archivo sea lo más pequeño posible:

| Posición | Contenido |
| --- | --- |
| 0 | AppID de Steam |
| 1 | Nombre del juego |
| 2 | Precio final en UAH |
| 3 | Precio original en UAH |
| 4 | Descuento en porcentaje |

La URL de la ficha, la imagen de cabecera y los campos constantes (`tienda`, `divisa`, `tipo`) se reconstruyen en `assets/app.js`, así que no ocupan espacio en el JSON.

## Ejecutar en local

No hace falta ninguna API key ni instalar dependencias para ver la web:

```bash
python -m http.server 8000
```

Abre `http://localhost:8000`.

## Actualizar los datos manualmente

El script necesita Python 3 y las dependencias `requests` y `beautifulsoup4`:

```bash
pip install requests beautifulsoup4
python scripts/actualizar_ofertas.py
```

Tarda unos minutos porque espera 7 segundos entre páginas para no saturar Steam. Si algo falla, conserva el JSON anterior.

## Actualización automática

El workflow `.github/workflows/actualizar-ofertas.yml` se ejecuta todos los días a las 19:00 UTC (GitHub puede retrasarlo) y también puede lanzarse a mano desde la pestaña Actions. Además se ejecuta al hacer push a `main` cuando cambian el script, la web o el propio workflow.
