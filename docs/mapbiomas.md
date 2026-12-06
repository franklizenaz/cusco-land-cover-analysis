# MapBiomas Perú: Uso para el análisis de cambios entre bosques y áreas agropecuarias

**Área de estudio:** provincia de Cusco  
**Fuente:** MapBiomas Perú – Cobertura y Uso del Suelo, Colección 4  
**Periodo de análisis:** 2013–2025  
**Objetivo:** identificar y cuantificar cambios entre coberturas boscosas y áreas agropecuarias.

---

## 1. ¿Qué es MapBiomas y qué buscamos obtener?

MapBiomas Perú publica mapas anuales de **cobertura y uso del suelo** elaborados a partir de imágenes satelitales **Landsat**. La *Colección 4* comprende el periodo 1985–2025 y tiene una resolución espacial de 30 m.

Cada píxel del mapa contiene un código que representa la cobertura o uso que MapBiomas le asignó en un año determinado. Al comparar los mapas de distintos años podemos identificar cambios de clase.

En esta investigación utilizaremos MapBiomas para:

1. Identificar las coberturas boscosas y agropecuarias presentes en la provincia.
2. Calcular la superficie que ocupa cada clase entre 2013 y 2025.
3. Identificar las áreas que pasan de bosque a uso agropecuario y, también, las transiciones inversas.
4. Localizar espacialmente esas transiciones para orientar el análisis posterior con imágenes Landsat.

> **Importante:** MapBiomas registra cambios entre categorías de cobertura y uso. No mide por sí solo la degradación interna de un bosque ni demuestra la causa del cambio. Las transiciones deben interpretarse como cambios cartográficos de clase y, cuando sea necesario, verificarse con imágenes de referencia independientes.

---

## 2. Clasificación de coberturas relevantes para el estudio

La leyenda de la Colección 4 está organizada jerárquicamente. Los códigos de nivel superior agrupan clases; para el análisis píxel a píxel se utilizan los códigos de las clases específicas.

### 2.1. Coberturas boscosas

| Código | Clase oficial | Interpretación para el estudio |
|---:|---|---|
| 3 | Bosque | Cobertura arbórea de dos tipos: los bosques muy húmedos de la zona norte del país y los relictos del centro y sur. Los primeros son siempre verdes, densos y con árboles que alcanzan hasta los 20 m. Los relictos se caracterizan por árboles dispersos, de porte bajo (hasta 10 m) y se ubican en laderas montañosas casi inaccesibles entre los 2800 y 3800 msnm o en zonas límites de actividad agrícola. |

### 2.2. Coberturas agropecuarias

| Código | Clase oficial | Qué representa |
|---:|---|---|
| 21 | Mosaico agropecuario | Áreas de uso agropecuario, en las cuales no fue posible separar las clases agricultura y pasto. También incluye agroforesteria. En el bioma Andes predomina la ganadería y el cultivo de cereales, tubérculos y hortalizas, ubicados en el fondo y laderas de valles interandinos.|
| 15 | Pasto (beta) | Áreas de pasto, plantado o natural, vinculadas a la actividad pecuaria. Los pastos naturales altoandinos están conformados por el grupo perteneciente a las gramíneas, seudogramíneas y hierbas. Las especies forrajeras cultivadas que existen en la región andina están conformadas por variedades de las especies alfalfa, avena y las pasturas asociadas Rye grass, Dactylis y trébol. |

### 2.3. Coberturas arbóreas de origen antrópico

| Código | Clase oficial | Interpretación para el estudio |
|---:|---|---|
| 9 | Plantación forestal | Esta cobertura corresponde a todas las áreas forestadas por especies exóticas (Pinus sp y Eucalyptus sp.) ubicadas en tierras con aptitud forestal en la región andina, desde aproximadamente 3000 a 3800 msnm. En estas superficies se han establecido árboles que conforman una masa boscosa y que tiene un diseño, tamaño y especies definidas para cumplir objetivos específicos como plantación productiva, fuente energética, protección de zonas agrícolas, protección de laderas, protección de espejos de agua, detener la erosión del suelo y regular el agua de escorrentía. Esta plantación forestal se desarrolla muy bien en climas desde subhúmedo hasta húmedo, es decir, precipitación mayor a 500 mm/año. |

### 2.4. Otras coberturas naturales

| Código | Clase | Por qué tenerla presente |
|---:|---|---|
| 12 | Formación herbácea | Pajonales compuestos por vigorosas gramíneas y césped de puna de poca altura o casi al ras del suelo. Esta cobertura se encuentra aproximadamente entre 3000 y 4800 msnm.|
| 66 | Matorral y otros arbustales | Cobertura vegetal con predominancia de arbustos (matorrales) y presencia de herbáceas, desde aproximadamente los 1500 hasta 3800 msnm, hasta el límite de los pajonales naturales. Se distinguen tres subtipos de matorral según las condiciones climáticas: Los matorrales a partir de 1500 msnm (norte del pais) son influenciados por la condición de humedad del suelo árido; los de piso medio y alto, entre los 2500 3800 msnm, están dominados por arbustos caducifolios y perennifolios en condiciones subhúmedas; y los del nivel superior, entre los 2000-3500 msnm (centro del país y valles interandinos), los 3500-3800 msnm (centro occidental) y entre los 3600 y 3800 (sur del país), donde en todos ellos existe mejor condición de humedad y menores valores de temperatura. |
| 82 | Herbazal inundable altoandino | Cobertura vegetal siempre verde, compacta y almohadillada, ubicada en los fondos de valles fluvio-glaciales, conos volcánicos y planicies o terrazas altoandinas. Se encuentran a partir de los 3800 msnm, sobre suelos permanentemente inundados y de mal drenaje. Conocida también como Bofedales. |
| 33 | Río, lago u océano | Extensión de agua superficial natural o artificial. Comprende ríos, lagos, lagunas, embalses y otros cuerpos de agua. |
| 92 | Superficie rocosa | Rocas naturalmente expuestas sin cobertura de suelo con presencia de vegetación rupícola y fuertes pendientes. Se encuentran principalmente en las zonas periglaciares o los bosques de piedra. |
| 68 | Otra área natural sin vegetación | Áreas naturales de escasa o nula vegetación no mapeadas en otras clases. Incluye suelos expuestos, conos de deyección, bordes de río, depósitos volcánicos, etc. |

### 2.5. Coberturas antrópicas y otras superficies

| Código | Clase | Por qué tenerla presente |
|---:|---|---|
| 24 | Infraestructura urbana | Áreas asociadas a centros urbanos, dónde se han identificado edificaciones construidas. Además se incluyó diversos tipos de infraestructura como parques urbanos, carreteras, aeropuertos, áreas industriales, bases militares, estaciones eléctricas y plantas fotovoltáicas. Cabe resaltar que las áreas que han sido mapeadas, son aquellas cuya respuesta espectral ha permitido diferenciarla de otras coberturas, por ello centros poblados pequeños no han sido identificados. |
| 30 | Minería | Áreas de extracción de minerales, con clara exposición del suelo, incluye metálica y no metálica. No se diferencia si es industrial, artesanal o ilegal. |

## 3. Limitaciones y consideraciones metodológicas

- **Resolución espacial:** MapBiomas Perú tiene una resolución espacial de 30 m, por lo que las coberturas de dimensiones reducidas, los elementos dispersos y las transiciones en áreas pequeñas pueden no identificarse adecuadamente.

- **Agrupación de usos agropecuarios:** La clase 21 (Mosaico agropecuario) integra agricultura, pastos, ganadería y sistemas agroforestales. Por tanto, no permite distinguir directamente la expansión de cultivos agrícolas de otros usos agropecuarios.

- **Interpretación de la clase 15:** La categoría Pasto (beta) comprende tanto pastos naturales como cultivados. En consecuencia, sus variaciones no pueden atribuirse exclusivamente a la expansión de actividades pecuarias ni utilizarse directamente como indicador de expansión agrícola.

- **Diferenciación de coberturas boscosas:** Las plantaciones forestales (clase 9) representan coberturas arbóreas establecidas mediante intervención humana y deben analizarse separadamente del bosque natural (clase 3). Su incorporación en los indicadores de superficie forestal podría alterar la interpretación de las pérdidas y ganancias de bosque natural.

- **Limitaciones en la interpretación de las transiciones:** Los cambios entre clases representan diferencias en la clasificación anual de los píxeles y no necesariamente transformaciones verificadas en campo. Una transición entre bosque y otra cobertura no demuestra por sí sola deforestación, regeneración natural ni la causa de la transformación.

- **Diferencia entre cambios brutos y netos:** Las superficies que transitan hacia una cobertura no equivalen a su incremento neto. Este último depende también de las transiciones de salida. Por ello, las entradas, salidas y variaciones netas deben calcularse y reportarse por separado.

- **Incertidumbre de clasificación:** Las matrices de transición pueden incorporar errores de clasificación de los mapas anuales. Las transiciones detectadas deben interpretarse considerando esta incertidumbre y, cuando sea necesario, contrastarse con imágenes satelitales de referencia independientes.

- **Limitaciones de las clases naturales no boscosas:** Las formaciones herbáceas (clase 12), los matorrales y otros arbustales (clase 66), y los herbazales inundables altoandinos (clase 82) corresponden a coberturas naturales distintas. Sus transiciones no deben interpretarse automáticamente como cambios de uso agropecuario.

- **Alcance temporal del análisis:** La comparación entre 2013 y 2025 permite identificar diferencias entre los años extremos, pero no determina por sí sola el momento exacto en que ocurrió cada transición. Para ello es necesario examinar las matrices de años consecutivos y complementar el análisis con series temporales Landsat.

- **Validación independiente:** MapBiomas constituye una fuente de referencia para identificar y cuantificar cambios cartográficos de cobertura y uso del suelo, pero no sustituye la validación independiente de los eventos identificados mediante imágenes satelitales y otros datos de referencia.

---

## 5. Fuentes oficiales

1. **MapBiomas Perú – Cobertura y Uso del Suelo, Colección 4.** Descripción del producto, periodo, resolución y leyenda:  
   https://peru.mapbiomas.org/iniciativas-y-productos/cobertura-y-uso-del-suelo/cobertura/

2. **MapBiomas Perú – Mapas de las Colecciones.** Descarga GeoTIFF y ruta del Asset de Google Earth Engine:  
   https://peru.mapbiomas.org/descargas/mapas-de-las-colecciones/

3. **MapBiomas Perú – Información de las Leyendas.** Códigos y descripción detallada por bioma:  
   https://peru.mapbiomas.org/descargas/informacion-de-las-leyendas/

4. **MapBiomas Perú – ATBD General, Colección 4.0 (2026).** Metodología y descripción de clases:  
   https://peru.mapbiomas.org/wp-content/uploads/sites/6/2026/10/ATBD-General-MapBiomas-Peru-Coleccion-4.0-ES.pdf

Los datos de MapBiomas son públicos y se distribuyen bajo licencia CC BY 4.0. Cita a MapBiomas Perú y especifica la Colección 4, el periodo consultado y la fecha de acceso.
