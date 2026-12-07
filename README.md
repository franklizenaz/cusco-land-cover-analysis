# Cambio de cobertura del suelo en Cusco

Proyecto de análisis multitemporal de cobertura y uso del suelo en la provincia de Cusco (2013–2025). Integra clasificaciones de **MapBiomas Perú** con series espectrales de **Landsat 8** para estudiar transiciones de cobertura, caracterizar trayectorias de cambio mediante **LandTrendr** y construir un dataset orientado al forecasting.

## Flujo de trabajo

El procesamiento está organizado en cinco notebooks secuenciales:

| Notebook | Proceso |
|---|---|
| `01_identify_area_polygon.ipynb` | Selección, validación y exportación del área de estudio (provincia de Cusco). |
| `02_explore_mapbiomas.ipynb` | Exploración de MapBiomas, cálculo de superficies, matrices de transición y exportación de rasters. |
| `03_landtrendr_analysis.ipynb` | Preprocesamiento de Landsat 8, cálculo de NBR, NDVI y NDMI, generación de compuestos anuales y ejecución de LandTrendr por teselas. |
| `04_integracion_landtrendr_mapbiomas.ipynb` | Integración de los productos, comparación espacial y temporal de eventos y transiciones, y generación de tablas y mapas de coincidencia. |
| `05_construccion_dataset_forecasting.ipynb` | Construcción del dataset píxel-año con variables espectrales históricas y etiquetas de cobertura para el año siguiente. |

**Secuencia:** delimitación del área → análisis de coberturas → detección espectral de cambios → integración y comparación → dataset de forecasting.

## Tecnologías y fuentes

- [Google Earth Engine](https://earthengine.google.com/) para el procesamiento geoespacial en la nube.
- [Landsat 8 Collection 2 Level-2](https://www.usgs.gov/landsat-missions/landsat-8) para las series de imágenes.
- [MapBiomas Perú – Colección 4](https://peru.mapbiomas.org/) como fuente de cobertura y uso del suelo.
- [LandTrendr](https://developers.google.com/earth-engine/apidocs/ee-algorithms-temporalsegmentation-landtrendr) para la segmentación temporal de trayectorias espectrales.
- Python para el procesamiento, integración, análisis y exportación de datos.

## Documentación

La documentación complementaria contiene el detalle técnico y metodológico de cada componente:

- [`mapbiomas.md`](mapbiomas.md): leyenda, clases y criterios de análisis de MapBiomas.
- [`spectral-indices.md`](spectral-indices.md): definición y uso de NBR, NDVI y NDMI.
- [`ee-algorithms-temporalsegmentation-landtrendr.md`](ee-algorithms-temporalsegmentation-landtrendr.md): referencia del algoritmo LandTrendr.
- [`dataset_forecasting_guide.md`](dataset_forecasting_guide.md): estructura, variables, filtros y protocolo del dataset.

## Entorno

Instala las dependencias de Python desde el archivo incluido:

```bash
pip install -r requirements.txt
```

Los notebooks que utilizan Google Earth Engine requieren acceso y autenticación de una cuenta habilitada para Earth Engine. Ejecuta los notebooks en el orden indicado y verifica la disponibilidad de los insumos exportados por cada etapa antes de continuar.

## Estado del proyecto

El repositorio documenta el flujo de procesamiento y la construcción de los insumos analíticos. Los resultados, métricas y hallazgos se incorporarán cuando finalicen las etapas de análisis y evaluación.
