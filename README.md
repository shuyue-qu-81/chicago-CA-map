# chicago-CA-map
Interactive map of the Community Areas (CAs) in Chicago.

## Description
The interactive map shows the spatial distribution and area size of the 77 Community Areas in Chicago. Hover over or click any area to display its name and area (km²). The map uses the **Esri Light Gray** basemap by default, with a layer switcher in the top-right corner to toggle between **OpenStreetMap (Light)** and standard **OpenStreetMap** views. A small OpenStreetMap overview map is displayed in the bottom-right corner to provide geographic context at a broader spatial scale.

Area values were calculated by projecting the original shapefile onto UTM Zone 16N (EPSG:32616) in square kilometers, then reprojecting the boundaries back to WGS 84 (EPSG:4326) for web visualization. Boundary geometries are stored separately in `chicago_ca.geojson` for faster loading via GitHub Pages.

- **Data source:** [Chicago Data Portal](https://data.cityofchicago.org)
- **Tools & Libraries:** GeoPandas (geospatial preprocessing), Leaflet.js & D3.js (interactive web visualization)
  
## Interactive Map

Click the image below to open the interactive map.

[![Chicago Community Areas Map](map_preview.png)](https://shuyue-qu-81.github.io/chicago-CA-map/)

🔗 https://shuyue-qu-81.github.io/chicago-CA-map/

## Author
Shuyue
