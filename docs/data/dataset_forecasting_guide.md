# Dataset de forecasting de transiciones de cobertura

**Área de estudio:** Provincia de Cusco  
**Periodo de fuentes:** 2013–2025  
**Unidad de observación:** Píxel-año  
**Script de generación:** `05_construccion_dataset_forecasting.ipynb`

---

## 1. Descripción general

Dataset tabular por píxel y año de referencia (`t`) diseñado para estimar la cobertura de suelo en el año siguiente (`t+1`), incluyendo tanto eventos de cambio como de permanencia. Integra:

* **MapBiomas Perú (Colección 4):** clases de cobertura y transiciones anuales.
* **Landsat 8:** índices espectrales (NBR, NDVI, NDMI) y conteo de observaciones válidas (NOBS).

---

## 2. Estructura y requisitos de entrada

El notebook exporta los resultados particionados por año de referencia y tesela en `outputs/05_dataset_forecasting/`:

```text
outputs/05_dataset_forecasting/
├── dataset_parquet/
│   ├── anio_referencia=2015/
│   │   ├── tile_000.parquet
│   │   └── ...
│   └── ...
├── tablas/
│   ├── resumen_construccion_dataset.csv     # Controles y registros por tesela-año
│   ├── frecuencia_destinos_por_anio.csv     # Distribución anual de coberturas destino
│   └── frecuencia_transiciones_por_anio.csv # Matriz anual de transiciones
└── metadatos/
    ├── diccionario_variables.csv            # Esquema, tipos de dato y descripciones
    └── metadatos_dataset.json               # Parámetros de ejecución y reglas de agrupación
```

### Insumos requeridos
* `outputs/02_explore_mapbiomas/mapas_transiciones_raster/mapbiomas_transiciones_YYYY_YYYY.tif` (4 bandas: `clase_origen`, `clase_destino`, `transicion_clase`, `cambio_clase`).
* `outputs/03_landsat_landtrendr/indices_nobs/03_cusco_nobs_index_tile_NNN.tif` (52 bandas: NBR, NDVI, NDMI y NOBS por año para el periodo 2013–2025).

---

## 3. Esquema de agrupación temática

Se definen dos niveles de agregación a partir de las clases originales de MapBiomas para evaluar el desempeño de los modelos a distinta resolución temática:

| Clases MapBiomas | Cód. | Grupo (5 categorías) | Cód. | Macrogrupo (3 categorías) |
| :--- | :---: | :--- | :---: | :--- |
| `3` | **1** | Bosque natural | **1** | Cobertura forestal total |
| `9` | **2** | Plantación forestal | **1** | Cobertura forestal total |
| `21` | **3** | Mosaico agropecuario | **2** | Cobertura agropecuaria total |
| `15` | **4** | Pasto (beta) | **2** | Cobertura agropecuaria total |
| `12, 24, 30, 33, 66, 68, 82, 92` | **5** | Otras coberturas | **3** | Otras coberturas |

---

## 4. Construcción temporal y filtros de calidad

Cada observación requiere una ventana de tres años de historial espectral para predecir el estado en `t+1`:

* **Años de referencia (`t`):** 2015–2024 (utiliza historial de `t`, `t-1` y `t-2`).
* **Años objetivo (`t+1`):** 2016–2025.

**Criterios de inclusión por píxel:**
1. **Consistencia temporal:** La `clase_destino` de MapBiomas en `t-1 → t` debe coincidir exactamente con la `clase_origen` en `t → t+1`.
2. **Disponibilidad espectral:** `NOBS >= 2` y valores válidos en todos los índices espectrales durante los tres años del historial.

---

## 5. Diccionario resumido de variables

### 5.1. Identificación y control espacial/temporal
* **Ubicación:** `tile_id`, `fila_tesela`, `columna_tesela`, `x`, `y`.
* **Tiempo:** `anio_referencia` (`t`), `anio_objetivo` (`t+1`).
* **Validación:** `bloque_x`, `bloque_y`, `fold_espacial` (0–4, determinista), `split_temporal`.

### 5.2. Predictores espectrales
Se calculan para **NBR**, **NDVI** y **NDMI** (además de **NOBS** donde corresponda):

| Variable | Definición |
| :--- | :--- |
| `{indice}_lag0`, `lag1`, `lag2` | Valor anual del índice en `t`, `t-1` y `t-2` (aplica también a `nobs`). |
| `delta_{indice}_1y` | Diferencia interanual (`t` − `t-1`). |
| `pendiente_{indice}_3y` | Tasa de variación lineal entre `t-2` y `t`. |
| `media_{indice}_3y`, `std_{indice}_3y` | Media y desviación estándar en la ventana de 3 años. |
| `nobs_min_3y`, `nobs_sum_3y` | Mínimo y suma total de observaciones válidas en los 3 años. |

### 5.3. Coberturas y variables objetivo

| Variable | Rol / Descripción |
| :--- | :--- |
| `clase_origen`, `grupo5_origen`, `grupo3_origen` | Cobertura en `t` (predictores categóricos base). |
| `clase_destino`, `grupo5_destino`, `grupo3_destino` | Cobertura real observada en `t+1`. |
| `target_grupo5`, `target_grupo3` | Etiquetas objetivo principales para clasificación multiclase. |
| `transicion_grupo5`, `transicion_grupo3` | Objetivo alternativo codificado como `origen × 10 + destino` (ej. `11` = permanencia en grupo 1; `13` = cambio de 1 a 3). |
| `cambio_grupo5`, `cambio_grupo3` | Indicador binario de cambio (`1`) o permanencia (`0`). |

*(Nota: Si `grupo5_destino` y `target_grupo5` son idénticos en tipo y codificación, se recomienda depurar uno en futuras versiones del pipeline).*

---

## 6. Protocolo de modelamiento y validación

### Prevención de fuga de datos (*Data Leakage*)
* **Excluir de los predictores:** `anio_objetivo`, variables de ubicación/partición y cualquier variable derivada de `t+1` (`*_destino`, `target_*`, `transicion_*`, `cambio_*`).
* **Variables LandTrendr:** Los productos de segmentación del Notebook 03 se ajustaron sobre la serie completa (2013–2025). **No deben usarse directamente** como predictores, ya que filtran información futura; para integrarlos, deben recalcularse truncando la serie hasta el año `t` de cada observación.

### Partición sugerida
Dado que un mismo píxel aparece en múltiples años y existe autocorrelación espacial, **está prohibido realizar particiones aleatorias simples por filas**. Se debe combinar la partición temporal con validación cruzada por bloques (`fold_espacial`):

| Partición (`split_temporal`) | Año de referencia (`t`) | Año objetivo (`t+1`) |
| :--- | :---: | :---: |
| `train` | 2015–2020 | 2016–2021 |
| `val` | 2021–2022 | 2022–2023 |
| `test` | 2023–2024 | 2024–2025 |

---

## 7. Ejemplo de lectura en Python

```python
from pathlib import Path
import pandas as pd

DATASET_DIR = Path("outputs/05_dataset_forecasting/dataset_parquet")
archivos = sorted((DATASET_DIR / "anio_referencia=2020").glob("tile_*.parquet"))

df = pd.concat((pd.read_parquet(ruta) for ruta in archivos), ignore_index=True)
print(f"Dimensiones: {df.shape}")
```

---

## 8. Limitaciones metodológicas

* **Incertidumbre heredada:** El modelo aprende a predecir las etiquetas de MapBiomas, heredando sus errores de clasificación. Una evaluación temática rigurosa requiere validación externa en campo o con imágenes de alta resolución.
* **Resolución temática:** La clase `21` (Mosaico agropecuario) agrupa cultivos, pastos y agroforestería sin distinción; la clase `15` mezcla pastos naturales y cultivados; el grupo `Otras coberturas` es altamente heterogéneo.
* **Naturaleza espectral:** Los índices Landsat detectan cambios en el vigor y humedad de la vegetación, pero no identifican por sí solos el agente causal del cambio (ej. tala vs. incendio vs. sequía).

---

## 9. Trazabilidad del pipeline

| Notebook | Rol en el flujo de trabajo |
| :--- | :--- |
| `01_delimitacion_area` | Definición espacial de la provincia de Cusco. |
| `02_explore_mapbiomas` | Generación de rasters de transiciones y reglas de agrupación. |
| `03_landsat_landtrendr` | Cálculo de teselas anuales de índices espectrales y NOBS. |
| `04_integracion` | Mosaicos, controles de consistencia espacial y grillas de validación. |
| `05_construccion_dataset_forecasting` | Ensamblaje final del dataset píxel-año, tablas resumen y metadatos. |
