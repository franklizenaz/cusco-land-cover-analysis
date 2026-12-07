# Roadmap: Análisis y Forecasting de Cobertura del Suelo (Cusco)

> **Estado:** Planificación (Pre-EDA y Modelamiento)

---

## Fase 1: Auditoría final del dataset (`05_dataset_forecasting`)
* **Entregable:** `06_auditoria_qa_dataset.ipynb` (o sección de cierre en NB 05)
- [ ] Validar integridad de archivos Parquet por año (2015–2024) y conteo de teselas vs. `resumen_construccion_dataset.csv`.
- [ ] Verificar coincidencia de esquemas y tipos de datos contra `diccionario_variables.csv`.
- [ ] Confirmar ausencia de valores nulos o infinitos en predictores espectrales y etiquetas.
- [ ] Documentar registro final de exclusiones y versiones de insumos en `metadatos_dataset.json`.

## Fase 2: Análisis Exploratorio de Datos (EDA)
* **Entregable:** `07_eda_transiciones_espectral.ipynb` + tablas/figuras resumen
- [ ] Calcular matrices de transición anual y tasas de cambio/permanencia para los 5 grupos y 3 macrogrupos.
- [ ] Cuantificar el desbalance de clases en `train` (2015–2020), `val` (2021–2022) y `test` (2023–2024).
- [ ] Analizar la separabilidad espectral (`NDVI`, `NDMI`, `NBR`, deltas y pendientes) entre píxeles estables y píxeles con cambio.
- [ ] Evaluar cobertura de observaciones (`NOBS`) por año y bloque espacial para detectar sesgos de nubosidad.

## Fase 3: Diseño experimental y Baseline
* **Entregable:** `08_baseline_forecasting.ipynb` + configuración de experimento
- [ ] Fijar resolución temática principal (`target_grupo5` vs. `target_grupo3`) y evaluar viabilidad de modelado directo de transiciones (`transicion_grupo*`).
- [ ] Definir métricas de evaluación sensibles al desbalance (F1-Macro, F1 por clase minoritaria, Balanced Accuracy, Matriz de confusión).
- [ ] Implementar pipeline de validación combinando `split_temporal` y validación cruzada por `fold_espacial`.
- [ ] Entrenar modelo **Baseline** (ej. persistencia / heurística de no-cambio + Regresión Logística o LightGBM básico) para fijar el piso de rendimiento.

## Fase 4: Modelamiento, ajuste y evaluación espaciotemporal
* **Entregable:** `09_modelamiento_comparativo.ipynb` + artefactos de modelos
- [ ] Entrenar y comparar algoritmos tabulares (ej. LightGBM, XGBoost, Random Forest / CatBoost) con manejo de desbalance (pesos de clase o submuestreo controlado).
- [ ] Evaluar si la incorporación de variables de contexto espacial o coordenadas mejora o sobreajusta en `fold_espacial`.
- [ ] Auditar errores en el conjunto de validación (2021–2022): identificar qué pares origen-destino presentan mayor confusión.
- [ ] Ejecutar evaluación final en el conjunto de prueba (`test`: 2023–2024) y analizar estabilidad temporal/espacial de las métricas.

## Fase 5: Mapas de predicción e interpretación
* **Entregable:** `10_inferencia_espacial_interpretacion.ipynb` + rasters de salida + actualización de `README.md`
- [ ] Extraer importancia de variables (ej. SHAP o gain) para identificar qué índices/lags impulsan las transiciones críticas.
- [ ] Generar rasters espaciales de probabilidad de transición y cobertura proyectada para el periodo de prueba (`2024–2025`).
- [ ] Contrastar espacialmente los mapas predichos vs. MapBiomas para identificar patrones de error geográfico.
- [ ] Redactar síntesis de hallazgos, limitaciones metodológicas y actualizar enlaces en el `README.md` principal.

---

## Reglas de control del proyecto
* **Trazabilidad:** Todo script nuevo debe leer directamente de `outputs/05_dataset_forecasting/` sin modificar los Parquets originales.
* **Prevención de fuga de datos:** Prohibido incorporar productos retrospectivos de LandTrendr (2013–2025) sin truncamiento previo al año `t`.
* **Rigor interpretativo:** Distinguir explícitamente en reportes entre dinámica observada en MapBiomas, probabilidad predicha y causalidad en campo.
