# Procesamiento distribuido con Dask: arreglos, DataFrames y Machine Learning

> **Diplomado en Machine Learning y Data Science (MLDS) — Universidad Nacional de Colombia**  
> Módulo 3 · Introducción a Big Data y bases de datos relacionales · Unidad 4 · Procesamiento distribuido I

![Python](https://img.shields.io/badge/Python-informational?style=flat-square) ![dask](https://img.shields.io/badge/dask-informational?style=flat-square) ![dask-ml](https://img.shields.io/badge/dask--ml-informational?style=flat-square) ![pandas](https://img.shields.io/badge/pandas-informational?style=flat-square) ![numpy](https://img.shields.io/badge/numpy-informational?style=flat-square) ![pyarrow](https://img.shields.io/badge/pyarrow-informational?style=flat-square) ![h5py](https://img.shields.io/badge/h5py-informational?style=flat-square)

Unidad de cómputo paralelo con Dask: arreglos por bloques (*chunks*), DataFrames particionados leídos desde Apache Parquet, comparación de rendimiento con Pandas y flujo de Machine Learning con `dask-ml` (carga, preprocesamiento, validación cruzada, modelamiento y evaluación). El taller clasifica dígitos a partir de un archivo Parquet.

![Flujo de trabajo](figuras/00_flujo.png)

## Contenido

| # | Notebook | Tipo | Descripción | Colab |
|---|---|---|---|---|
| 1 | [`01_dask_arrays.ipynb`](notebooks/01_dask_arrays.ipynb) | Taller guiado | **Arreglos de Dask.** Arreglos determinísticos y aleatorios nativos, arreglos externos (HDF5), atributos, métodos, operaciones e indexación. | [![Abrir en Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/LCastillo9806/mlds-m3u4-dask-procesamiento-distribuido/blob/main/notebooks/01_dask_arrays.ipynb) |
| 2 | [`02_dask_dataframes.ipynb`](notebooks/02_dask_dataframes.ipynb) | Taller guiado | **DataFrames de Dask.** Creación, Apache Parquet, atributos y propiedades, métodos, filtrado y comparativa de rendimiento con Pandas (catálogo de Netflix). | [![Abrir en Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/LCastillo9806/mlds-m3u4-dask-procesamiento-distribuido/blob/main/notebooks/02_dask_dataframes.ipynb) |
| 3 | [`03_dask_ml.ipynb`](notebooks/03_dask_ml.ipynb) | Taller guiado | **Machine Learning con Dask.** Carga de datos, preprocesamiento, validación cruzada, modelamiento y evaluación con dask-ml. | [![Abrir en Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/LCastillo9806/mlds-m3u4-dask-procesamiento-distribuido/blob/main/notebooks/03_dask_ml.ipynb) |
| 4 | [`04_taller4_dask_digitos.ipynb`](notebooks/04_taller4_dask_digitos.ipynb) | Tarea | **Taller 4 — clasificación de dígitos con Dask.** Clasificación binaria sobre el dataset de dígitos manuscritos de UCI almacenado como Parquet particionado: selección de datos, características y etiqueta, validación cruzada, preprocesamiento, entrenamiento y evaluación con dask-ml. | [![Abrir en Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/LCastillo9806/mlds-m3u4-dask-procesamiento-distribuido/blob/main/notebooks/04_taller4_dask_digitos.ipynb) |

## Galería

**Resultado de la evaluación del modelo entrenado con Dask.**

<img src="figuras/04_taller4_dask_digitos_fig00.png" width="620">

## Conclusiones

- Dask ofrece APIs casi idénticas a NumPy, Pandas y scikit-learn, lo que facilita escalar código existente.
- La evaluación diferida permite optimizar el grafo de tareas antes de ejecutar; `compute()` dispara el cálculo.
- Para datos que caben en memoria Pandas puede ser más rápido: Dask aporta valor cuando los datos superan la RAM o hay varios núcleos o nodos.

## Documentación

| Documento | Markdown | PDF |
|---|---|---|
| Informe técnico (resultados, figuras y conclusiones) | [INFORME.md](docs/INFORME.md) | [INFORME.pdf](docs/INFORME.pdf) |
| Manual técnico (instalación, ejecución, datos, solución de problemas) | [MANUAL_TECNICO.md](docs/MANUAL_TECNICO.md) | [MANUAL_TECNICO.pdf](docs/MANUAL_TECNICO.pdf) |

## Ejecución rápida

**En Google Colab:** usa el botón *Abrir en Colab* de cada notebook en la tabla de contenido.

**En local:**

```bash
git clone https://github.com/LCastillo9806/mlds-m3u4-dask-procesamiento-distribuido.git
cd mlds-m3u4-dask-procesamiento-distribuido
python -m venv .venv
# Windows: .venv\Scripts\activate   |   Linux/macOS: source .venv/bin/activate
pip install -r requirements.txt
jupyter lab
```

## Datos

| Conjunto | Fuente |
|---|---|
| netflix2.parquet | Descargado desde el Drive del curso. |
| digits.zip / digits.parquet | https://raw.githubusercontent.com/mindlab-unal/mlds3-datasets/main/u4/digits.zip |

## Créditos

- **Autor:** Luis Alberto Castillo Sanabria ([@LCastillo9806](https://github.com/LCastillo9806)).
- **Programa:** Diplomado en Machine Learning y Data Science (MLDS) — Universidad Nacional de Colombia, cohorte 2023.
- Los enunciados, plantillas y textos guía de los talleres son material del equipo docente del diplomado; los créditos originales se conservan al final de cada notebook. Las soluciones, análisis y conclusiones son del autor.

## Parte del diplomado

Índice general: [diplomado-ml-datascience-unal](https://github.com/LCastillo9806/diplomado-ml-datascience-unal). Otros repositorios del mismo módulo:

- [mlds-m3u1-sql-sqlite-pandas](https://github.com/LCastillo9806/mlds-m3u1-sql-sqlite-pandas) — SQL con SQLite y Pandas: base de datos de Fórmula 1
- [mlds-m3u2-nosql-cassandra](https://github.com/LCastillo9806/mlds-m3u2-nosql-cassandra) — Bases de datos NoSQL columnares con Apache Cassandra (DataStax Astra)
- [mlds-m3u3-nosql-mongodb](https://github.com/LCastillo9806/mlds-m3u3-nosql-mongodb) — Bases de datos NoSQL documentales con MongoDB
- [mlds-m3u5-spark-databricks](https://github.com/LCastillo9806/mlds-m3u5-spark-databricks) — Apache Spark y Databricks: Spark SQL, RDD y Machine Learning
- [sistema-transporte-sql-sqlite](https://github.com/LCastillo9806/sistema-transporte-sql-sqlite) — Sistema de transporte basado en SQL: modelo relacional con triggers y vistas
