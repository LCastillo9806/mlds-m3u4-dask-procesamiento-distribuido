# Manual técnico — Procesamiento distribuido con Dask: arreglos, DataFrames y Machine Learning

Repositorio: https://github.com/LCastillo9806/mlds-m3u4-dask-procesamiento-distribuido · Módulo 3 · Introducción a Big Data y bases de datos relacionales · Unidad 4 · Procesamiento distribuido I

## 1. Propósito

Este manual explica cómo instalar el entorno, obtener los datos y ejecutar los notebooks del repositorio, y documenta su estructura técnica y los problemas conocidos.

## 2. Estructura del repositorio

```text
mlds-m3u4-dask-procesamiento-distribuido/
├── README.md
├── requirements.txt
├── notebooks/
│   ├── 01_dask_arrays.ipynb
│   ├── 02_dask_dataframes.ipynb
│   ├── 03_dask_ml.ipynb
│   ├── 04_taller4_dask_digitos.ipynb
├── figuras/            # figuras extraídas de las salidas y diagramas
└── docs/
    ├── INFORME.md / INFORME.pdf
    └── MANUAL_TECNICO.md / MANUAL_TECNICO.pdf
```

## 3. Requisitos

- Python 3.10 o superior (los notebooks se ejecutaron originalmente en Google Colab con Python 3.10).
- Navegador web y cuenta de Google para ejecutar en Colab, o Jupyter Lab en local.

| Paquete | Uso |
|---|---|
| `dask[complete]` | cómputo paralelo y distribuido |
| `dask-ml` | machine learning escalable con Dask |
| `pandas` | manipulación de datos tabulares |
| `numpy` | cómputo numérico con arreglos |
| `pyarrow` | lectura de Apache Parquet |
| `h5py` | archivos HDF5 |
| `psutil` | información de memoria y CPU |
| `scikit-learn` | aprendizaje automático |
| `matplotlib` | visualización 2D/3D |
| `jupyter` | entorno de notebooks |

## 4. Ejecución en Google Colab (recomendada)

1. Abre el notebook con el botón *Abrir en Colab* (tabla siguiente).
2. Ejecuta las celdas en orden (`Entorno de ejecución → Ejecutar todas`).
3. Si una celda instala paquetes con `!pip install`, reinicia el entorno cuando Colab lo solicite.
4. Las celdas de envío al calificador del curso (`session`, `rlxcrypt`, UNCode) solo funcionaban con credenciales del curso: puedes omitirlas.

| Notebook | Colab |
|---|---|
| 01_dask_arrays.ipynb | [![Abrir en Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/LCastillo9806/mlds-m3u4-dask-procesamiento-distribuido/blob/main/notebooks/01_dask_arrays.ipynb) |
| 02_dask_dataframes.ipynb | [![Abrir en Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/LCastillo9806/mlds-m3u4-dask-procesamiento-distribuido/blob/main/notebooks/02_dask_dataframes.ipynb) |
| 03_dask_ml.ipynb | [![Abrir en Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/LCastillo9806/mlds-m3u4-dask-procesamiento-distribuido/blob/main/notebooks/03_dask_ml.ipynb) |
| 04_taller4_dask_digitos.ipynb | [![Abrir en Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/LCastillo9806/mlds-m3u4-dask-procesamiento-distribuido/blob/main/notebooks/04_taller4_dask_digitos.ipynb) |

## 5. Ejecución local

```bash
git clone https://github.com/LCastillo9806/mlds-m3u4-dask-procesamiento-distribuido.git
cd mlds-m3u4-dask-procesamiento-distribuido
python -m venv .venv
# Windows
.venv\Scripts\activate
# Linux / macOS
source .venv/bin/activate
pip install -r requirements.txt
jupyter lab
```

Las celdas propias de Colab (`google.colab.drive.mount`, `files.upload`) deben reemplazarse por rutas locales al ejecutar fuera de Colab.

## 6. Datos

| Conjunto | Fuente |
|---|---|
| netflix2.parquet | Descargado desde el Drive del curso. |
| digits.zip / digits.parquet | https://raw.githubusercontent.com/mindlab-unal/mlds3-datasets/main/u4/digits.zip |

Los datos no se versionan en el repositorio: se descargan desde las celdas de cada notebook o deben ubicarse junto a él.

## 7. Descripción técnica de los notebooks

### `01_dask_arrays.ipynb`

Arreglos de Dask — Arreglos determinísticos y aleatorios nativos, arreglos externos (HDF5), atributos, métodos, operaciones e indexación.

| Elemento | Valor |
|---|---|
| Celdas de código | 64 |
| Celdas de texto | 68 |
| Celdas ejecutadas | 0 |
| Figuras en las salidas | 0 |
| Librerías importadas | `dask`, `h5py`, `numpy`, `os`, `psutil`, `time` |
| Funciones definidas | — |

### `02_dask_dataframes.ipynb`

DataFrames de Dask — Creación, Apache Parquet, atributos y propiedades, métodos, filtrado y comparativa de rendimiento con Pandas (catálogo de Netflix).

| Elemento | Valor |
|---|---|
| Celdas de código | 65 |
| Celdas de texto | 68 |
| Celdas ejecutadas | 0 |
| Figuras en las salidas | 0 |
| Librerías importadas | `dask`, `numpy`, `pandas`, `psutil` |
| Funciones definidas | `get_digits` |

### `03_dask_ml.ipynb`

Machine Learning con Dask — Carga de datos, preprocesamiento, validación cruzada, modelamiento y evaluación con dask-ml.

| Elemento | Valor |
|---|---|
| Celdas de código | 14 |
| Celdas de texto | 18 |
| Celdas ejecutadas | 0 |
| Figuras en las salidas | 0 |
| Librerías importadas | `dask`, `dask_ml`, `matplotlib`, `sklearn` |
| Funciones definidas | — |

### `04_taller4_dask_digitos.ipynb`

Taller 4 — clasificación de dígitos con Dask — Clasificación binaria sobre el dataset de dígitos manuscritos de UCI almacenado como Parquet particionado: selección de datos, características y etiqueta, validación cruzada, preprocesamiento, entrenamiento y evaluación con dask-ml.

| Elemento | Valor |
|---|---|
| Celdas de código | 23 |
| Celdas de texto | 48 |
| Celdas ejecutadas | 19 |
| Figuras en las salidas | 1 |
| Librerías importadas | `IPython`, `dask`, `dask_ml`, `matplotlib` |
| Funciones definidas | `filter_data`, `get_x_y`, `get_splits`, `preprocess_data`, `get_model`, `evaluate_model` |

## 8. Problemas conocidos y solución

La ejecución guardada de los notebooks no contiene celdas con error.

- `ModuleNotFoundError`: instala el paquete indicado con `pip install <paquete>` o revisa `requirements.txt`.
- `FileNotFoundError`: ejecuta primero la celda de descarga de datos o ajusta la ruta del archivo.
- Versiones: los notebooks se escribieron en 2023; si una API cambió (p. ej. parámetros obsoletos de scikit-learn o pandas), consulta el aviso `FutureWarning` y ajusta el argumento.
