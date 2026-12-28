# Detalle de mapeo OSM

**En línea:** https://detalle.osm.lat

Mapa web que muestra, con hexágonos de colores, qué tan detallado está OpenStreetMap en cada zona: nodos, etiquetas, etiquetas por elemento, metros de acera y de bordillo, edificios, direcciones y un índice de detalle que los combina.

Creado por [AC3](https://ac3.org.co), la Asociación de Cartografía Colaborativa de Colombia, capítulo de OpenStreetMap en Colombia, y desarrollado en conjunto con [Rumbo Digital](https://rumbo.digital).

## Cómo funciona
- Es una sola página (`index.html`), sin servidor propio ni datos guardados.
- Al acercarse a zoom 16 o más, la página baja los datos OSM de la zona visible desde un servidor [Overpass](https://wiki.openstreetmap.org/wiki/Overpass_API). Por defecto usa `overpass.ac3.org.co`, y en «Opciones» se puede elegir otro. Las cuentas se hacen en el navegador.
- Hexágonos con [H3](https://h3geo.org/). Cada botón de tamaño es un nivel de H3, ajustado al zoom.
- Enlace permanente en la dirección: `#zoom/lat/lon/medida/tamaño`.
- Para ver una ciudad entera está el [mapa de densidad de nodos de tyrasd](https://tyrasd.github.io/osm-node-density/).

## Usarlo en local
Abrir `index.html` en el navegador. No necesita instalar nada.

## Créditos
Datos © colaboradores de OpenStreetMap (ODbL). Fondo con las teselas vectoriales de AC3 (teselas.ac3.org.co, esquema OpenMapTiles). Librerías: Leaflet y h3-js.

## English
Web map showing how detailed OpenStreetMap is, using H3 hexagons. It loads data live from an Overpass server (zoom 16+) and computes everything in the browser. Made by AC3, the OpenStreetMap chapter in Colombia.

## Licencia

Código bajo licencia MIT (ver LICENSE). Los datos son de OpenStreetMap © colaboradores de OpenStreetMap, licencia ODbL.
