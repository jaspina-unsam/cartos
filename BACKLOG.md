> Documento para listar tareas. Cada tarea debe tener un nombre, descripción y horas de trabajo estimadas.

Las horas son estimaciones con margen para retomar el ritmo de escribir código a mano.

## Bloque 1 · Mapas vectoriales (≈ 1,5 h)

### T01 · Entorno de trabajo
- **Descripción:** crear un entorno virtual con Python 3.13 (la 3.15, que es la versión por defecto, puede no tener todas las librerías compiladas) e instalar geopandas, matplotlib, contextily e ipykernel. Abrir un notebook en VS Code con ese kernel. Dejar un `requirements.txt` y decidir si los datos descargados van al repo o al `.gitignore`.
- **Horas estimadas:** 0,25

### T02 · Mapa de Argentina por provincias
- **Descripción:** leer la capa `ign:provincia` del WFS del IGN con geopandas. Explorar `.crs`, `.columns` y `.head()`. Quedarse con la Argentina continental (la Antártida y las islas deforman el mapa). Comparar el mapa en EPSG:4326 contra una faja POSGAR 2007 (EPSG:5343 a 5349). Guardar la capa en disco para no pedírsela al IGN en cada corrida. Termina cuando hay un mapa de provincias proyectado y exportado como imagen.
- **Horas estimadas:** 0,5

### T03 · Mapa del AMBA con mapa de fondo
- **Descripción:** leer `ign:departamento` y quedarse con CABA y los 24 partidos del Gran Buenos Aires (definición del INDEC). Reproyectar a EPSG:3857 y agregar un mapa de fondo con contextily: uno de calles y uno satelital (`Esri.WorldImagery`). Opcional: etiquetas con el nombre de cada partido.
- **Horas estimadas:** 0,5 a 0,75

## Bloque 2 · Imágenes raster (≈ 8 a 12 h, varias sesiones)

### T04 · Primeros pasos con raster
- **Descripción:** entender qué es un raster (píxeles, bandas, CRS, transformación afín, valores sin dato). Instalar rasterio, abrir un modelo de elevación del AMBA, mirar sus metadatos, plotearlo y superponerle los partidos de T03. Fuente abierta y sin cuenta: la tesela del Copernicus DEM que cubre el AMBA (`Copernicus_DSM_COG_10_S35_00_W059_00_DEM`, unos 40 MB, en el bucket público `copernicus-dem-30m` de AWS).
- **Horas estimadas:** 1,5 a 2

### T05 · Luces nocturnas en Argentina y el AMBA
- **Descripción:** conseguir un compuesto anual de luces nocturnas VIIRS (Earth Observation Group de la Colorado School of Mines o NASA Black Marble; las dos piden una cuenta gratuita, y los archivos globales pesan varios GB). Recortarlo a Argentina y al AMBA y mapearlo. Comparar escala lineal contra logarítmica.
- **Horas estimadas:** 2 a 4

### T06 · Luminosidad por partido
- **Descripción:** calcular estadística zonal (suma y promedio de luminosidad de T05 dentro de cada partido de T03), por ejemplo con rasterstats o exactextract, y hacer un mapa coroplético con el resultado. Es el primer cruce entre raster y vector: la operación que permite juntar datos satelitales con datos por zona.
- **Horas estimadas:** 1,5 a 2

### T07 · Imagen satelital óptica del AMBA (Sentinel-2)
- **Descripción:** buscar una escena Sentinel-2 sin nubes sobre el AMBA en el catálogo STAC abierto Earth Search de Element 84 (no pide cuenta) con pystac-client. Leer solo la ventana del AMBA de las bandas roja, verde y azul y armar una imagen en color verdadero, a 10 m de resolución. Es lo más parecido a la vista satelital de Google Maps.
- **Horas estimadas:** 3 a 4
