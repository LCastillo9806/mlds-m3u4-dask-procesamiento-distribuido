# Informe técnico — Procesamiento distribuido con Dask: arreglos, DataFrames y Machine Learning

| Campo | Detalle |
|---|---|
| Autor | Luis Alberto Castillo Sanabria |
| Programa | Diplomado en Machine Learning y Data Science (MLDS) — Universidad Nacional de Colombia |
| Módulo | Módulo 3 · Introducción a Big Data y bases de datos relacionales |
| Unidad | Unidad 4 · Procesamiento distribuido I |
| Periodo | 2023 |
| Repositorio | https://github.com/LCastillo9806/mlds-m3u4-dask-procesamiento-distribuido |

## 1. Resumen

Unidad de cómputo paralelo con Dask: arreglos por bloques (*chunks*), DataFrames particionados leídos desde Apache Parquet, comparación de rendimiento con Pandas y flujo de Machine Learning con `dask-ml` (carga, preprocesamiento, validación cruzada, modelamiento y evaluación). El taller clasifica dígitos a partir de un archivo Parquet.

## 2. Objetivos

- Crear y operar arreglos de Dask a partir de NumPy, datos aleatorios y HDF5.
- Leer, filtrar y agregar DataFrames particionados desde Parquet.
- Entender la evaluación diferida (*lazy*) y el grafo de tareas.
- Entrenar y evaluar modelos con dask-ml.

## 3. Metodología

El trabajo se desarrolló en notebooks de Jupyter ejecutados en Google Colab, siguiendo el flujo de la figura. Cada notebook combina explicación conceptual, código y salidas (tablas y gráficas), de modo que el análisis es reproducible.

![Figura 1](../figuras/00_flujo.png)

*Figura 1. Flujo de trabajo de la unidad (diagrama elaborado para este informe).*

Herramientas principales: `dask[complete]`, `dask-ml`, `pandas`, `numpy`, `pyarrow`, `h5py`, `psutil`, `scikit-learn`, `matplotlib`.

## 4. Desarrollo y resultados

### 4.1 Arreglos de Dask

**Tipo:** Taller guiado · **Notebook:** [`01_dask_arrays.ipynb`](../notebooks/01_dask_arrays.ipynb)

Arreglos determinísticos y aleatorios nativos, arreglos externos (HDF5), atributos, métodos, operaciones e indexación.

### 4.2 DataFrames de Dask

**Tipo:** Taller guiado · **Notebook:** [`02_dask_dataframes.ipynb`](../notebooks/02_dask_dataframes.ipynb)

Creación, Apache Parquet, atributos y propiedades, métodos, filtrado y comparativa de rendimiento con Pandas (catálogo de Netflix).

### 4.3 Machine Learning con Dask

**Tipo:** Taller guiado · **Notebook:** [`03_dask_ml.ipynb`](../notebooks/03_dask_ml.ipynb)

Carga de datos, preprocesamiento, validación cruzada, modelamiento y evaluación con dask-ml.

### 4.4 Taller 4 — clasificación de dígitos con Dask

**Tipo:** Tarea · **Notebook:** [`04_taller4_dask_digitos.ipynb`](../notebooks/04_taller4_dask_digitos.ipynb)

Clasificación binaria sobre el dataset de dígitos manuscritos de UCI almacenado como Parquet particionado: selección de datos, características y etiqueta, validación cruzada, preprocesamiento, entrenamiento y evaluación con dask-ml.

![Figura 2](../figuras/04_taller4_dask_digitos_fig00.png)

*Figura 2. Resultado de la evaluación del modelo entrenado con Dask.*

## 5. Conclusiones

1. Dask ofrece APIs casi idénticas a NumPy, Pandas y scikit-learn, lo que facilita escalar código existente.
2. La evaluación diferida permite optimizar el grafo de tareas antes de ejecutar; `compute()` dispara el cálculo.
3. Para datos que caben en memoria Pandas puede ser más rápido: Dask aporta valor cuando los datos superan la RAM o hay varios núcleos o nodos.

## 6. Datos

| Conjunto | Fuente |
|---|---|
| netflix2.parquet | Descargado desde el Drive del curso. |
| digits.zip / digits.parquet | https://raw.githubusercontent.com/mindlab-unal/mlds3-datasets/main/u4/digits.zip |

## 7. Créditos

- **Autor:** Luis Alberto Castillo Sanabria ([@LCastillo9806](https://github.com/LCastillo9806)).
- **Programa:** Diplomado en Machine Learning y Data Science (MLDS) — Universidad Nacional de Colombia, cohorte 2023.
- Los enunciados, plantillas y textos guía de los talleres son material del equipo docente del diplomado; los créditos originales se conservan al final de cada notebook. Las soluciones, análisis y conclusiones son del autor.
