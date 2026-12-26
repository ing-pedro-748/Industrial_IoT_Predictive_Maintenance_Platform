# Industrial IoT Predictive Maintenance Platform

Plataforma de **detección de anomalías en turbinas eólicas** construida sobre datos SCADA reales del dataset **CARE to Compare V6** (Zenodo 15846963).

El objetivo es aprender el comportamiento operacional normal de cada turbina e identificar desviaciones tempranas, evitando fugas de información y manteniendo el dataset original inmutable.

> **Estado actual:** Fases 0–5 implementadas en modo *local-first*. Fases 6 (parcial), 7 y 8 pendientes.

---

## Índice

- [Dataset (hechos verificados)](#dataset-hechos-verificados)
- [Arquitectura](#arquitectura)
- [Estado del roadmap](#estado-del-roadmap)
- [Resultados de Machine Learning](#resultados-de-machine-learning)
- [Estructura del repositorio](#estructura-del-repositorio)
- [Instalación y uso](#instalación-y-uso)
- [Notebooks](#notebooks)
- [Documentación e informes](#documentación-e-informes)
- [Decisiones y principios](#decisiones-y-principios)
- [Próximos pasos](#próximos-pasos)

---

## Dataset (hechos verificados)

Todas las cifras provienen de la auditoría local sobre el archivo `CARE_To_Compare.zip` (no de la documentación publicada).

| Concepto | Valor verificado |
|---|---|
| Series / datasets CSV | **95** (A: 22, B: 15, C: 58) |
| Turbinas | **36** (A: 5, B: 9, C: 22) |
| Filas totales | **5.242.948** |
| Tamaño descomprimido | **~19,99 GB** |
| Frecuencia | **10 minutos** (mediana verificada) |
| Eventos | **45 anomalía + 50 normal** (README de Zenodo indica 44/51) |
| Columnas por parque | A: 86 · B: 257 · C: 957 |
| Valores nulos | 175.816 celdas (concentradas en Farm C `dataset 36`) |
| Gaps > 10 min | A: 460 · B: 87 · C: 40 (hasta ~10 días) |

Las columnas meta son comunes en los tres parques: `time_stamp`, `asset_id`, `id`, `train_test`, `status_type_id`. Los nombres de sensores **no son equivalentes entre parques**: la equivalencia se estudia mediante `feature_description.csv` (descripción, unidad, `is_angle`, `is_counter`).

Los datos originales se conservan sin modificar en `data/raw/care_to_compare/` y **están excluidos de Git**.

---

## Arquitectura

Arquitectura híbrida batch/streaming inspirada en Lambda, con desarrollo **local-first** y opción de despliegue en AWS.

```mermaid
flowchart LR
    A[CARE to Compare V6] --> B[Python / Pandas]
    B --> C[Spark Batch\nBronze / Silver / Gold]
    C --> D[ML\nZ-score · Isolation Forest]
    D --> E[MLflow\nTracking + Registry]
    E --> F[FastAPI\nInferencia]
    A --> G[Sensor Simulator]
    G --> H[Kafka\nsensor-telemetry]
    H --> I[Streaming Consumer\nVentanas]
    I --> F
    F --> J[Data Warehouse\nSnowflake / DuckDB]
    C --> J
    J --> K[Power BI]
```

Responsabilidades: **Kafka** transporte de eventos · **Spark** procesamiento · **Airflow** orquestación batch · **S3** Data Lake · **Snowflake** analítica · **MLflow** experimentos y modelos · **FastAPI** inferencia · **Power BI** visualización.

Ver detalles en [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md) y [`docs/TECH_STACK.md`](docs/TECH_STACK.md).

---

## Estado del roadmap

| Fase | Estado | Entregables principales |
|---|---|---|
| 0 — Exploración y auditoría | ✅ Completada | `01_dataset_exploration.ipynb`, `dataset_audit_initial.md`, inventario |
| 1 — Preparación de datos | ✅ Implementada | diccionario, esquema canónico, validación, perfilado de 95 archivos, equivalencia piloto |
| 2 — ML / Anomaly Detection | ✅ Implementada | Z-score, Isolation Forest, LOTO, rolling features, calibración, MLflow |
| 3 — Data Lake / Spark Batch | 🟡 Parcial (Farm A) | Bronze/Silver/Gold en Parquet, particionado por `asset_id` |
| 4 — Streaming | 🟡 Demo local | Simulador, agregador de ventanas, helpers Kafka, `docker-compose.kafka.yml` |
| 5 — Orquestación y DW | 🟡 Implementado | DAGs Airflow, DDL Snowflake, KPIs SQL, helper DuckDB |
| 6 — MLOps / Serving | 🟡 Parcial | MLflow Tracking + Registry, FastAPI, Dockerfile |
| 7 — Dashboard Power BI | ⏳ Pendiente | — |
| 8 — Cloud / DevOps | ⏳ Pendiente | — |

---

## Resultados de Machine Learning

Evaluación **Leave-One-Turbine-Out (LOTO)** sobre Farm A: la turbina de test nunca participa en el entrenamiento ni en la calibración de umbrales.

**Z-score con features rolling (1h/6h) y umbral calibrado por fold:**

| Farm | Turbinas | Precision | Recall | F1 | Falsas alarmas/día | Event detection rate |
|---|---|---|---|---|---|---|
| A | 5 | 0,420 | 0,690 | **0,514** | 14,76 | 1,0 |
| B | 9 | 0,411 | 0,520 | **0,455** | 61,98 | 1,0 |
| C | 22 | 0,327 | 0,656 | **0,410** | 37,10 | 1,0 |

**Isolation Forest (Farm A, LOTO):** F1 0,109 / 0,194 / 0,293 para contamination 0,05 / 0,10 / 0,15.

**Modelo registrado:** `if_farmA` v1 en MLflow (`sqlite:///mlflow.db`), artefacto local `models/if_a.pkl`, servido por `src/api/main.py`.

> Nota metodológica: las etiquetas por intervalo de evento se usan **solo para evaluación**, nunca como features. No se realizan divisiones aleatorias.

---

## Estructura del repositorio

```text
.
├── dags/                    # DAGs de Airflow (batch y entrenamiento)
├── data/
│   ├── raw/care_to_compare/ # Dataset original (ignorado por Git)
│   ├── interim/             # Extracciones temporales
│   ├── lake/                # Bronze / Silver / Gold (ignorado)
│   └── warehouse.duckdb     # DW local de pruebas (ignorado)
├── docs/                    # OVERVIEW, ARCHITECTURE, ROADMAP, TECH_STACK
├── models/                  # Modelos serializados para inferencia
├── notebooks/               # 01..11 (exploración, ML, MLOps, pipeline, DW)
├── reports/                 # Auditoría, inventarios, métricas y decisiones
├── sql/snowflake/           # DDL y consultas KPI
├── src/
│   ├── api/                 # FastAPI (/health, /predict)
│   ├── features/            # Rolling, lags, min/max, conjuntos piloto
│   ├── ingestion/
│   ├── ml/                  # Baseline, Isolation Forest, LOTO, MLflow
│   ├── pipelines/           # Bronze / Silver / Gold con Spark
│   ├── profiling/           # Perfilado masivo y equivalencia
│   ├── schemas/             # Esquema canónico
│   ├── streaming/           # Simulador, ventanas, helpers Kafka
│   ├── utils/               # Carga unificada zip/disco
│   ├── validation/          # Reglas de calidad
│   └── warehouse/           # Helper DuckDB
├── Dockerfile
├── docker-compose.yml       # FastAPI
├── docker-compose.kafka.yml # Kafka local
└── requirements.txt
```

---

## Instalación y uso

### Entorno local (Windows / Linux)

```bash
python -m venv .venv
# Windows
.venv\Scripts\activate
# Linux / macOS
source .venv/bin/activate

pip install -r requirements.txt
```

**Colocar el dataset** en `data/raw/care_to_compare/CARE_To_Compare.zip` (o extraer la carpeta `CARE_To_Compare/` en la misma ruta). El loader detecta automáticamente ambos formatos.

**Requisitos adicionales para Spark en Windows:**
- Java 17+ (`JAVA_HOME`)
- Hadoop winutils (`HADOOP_HOME` apuntando a una carpeta `bin/` con `winutils.exe` y `hadoop.dll`)
- `PYSPARK_PYTHON` apuntando al Python del entorno virtual

### Ejecutar la API

```bash
uvicorn src.api.main:app --reload
# http://localhost:8000/health  ·  POST http://localhost:8000/predict
```

O con Docker:

```bash
docker compose up --build
```

### Kafka (opcional, requiere Docker)

```bash
docker compose -f docker-compose.kafka.yml up -d
```

---

## Notebooks

Los notebooks están pensados para **ejecutarse en Google Colab o local** y contienen únicamente análisis y visualización; la lógica reutilizable vive en `src/`. En Colab, montar Drive y ajustar `DATASET_DIR_OVERRIDE` en la celda de configuración del notebook 01.

| # | Notebook | Contenido |
|---|---|---|
| 01 | `01_dataset_exploration.ipynb` | Auditoría inicial del dataset |
| 02 | `02_data_preparation.ipynb` | Validación y esquema |
| 03 | `03_pilot_variables.ipynb` | Equivalencia y variables piloto |
| 04 | `04_baseline_statistical.ipynb` | Z-score |
| 05 | `05_isolation_forest.ipynb` | Isolation Forest |
| 06 | `06_loto.ipynb` | Leave-One-Turbine-Out |
| 07 | `07_rolling_loto.ipynb` | Rolling + calibración |
| 08 | `08_mlflow_tracking.ipynb` | Registro de experimentos |
| 09 | `09_spark_batch.ipynb` | Bronze / Silver / Gold |
| 10 | `10_streaming_demo.ipynb` | Demo de streaming |
| 11 | `11_warehouse_kpis.ipynb` | Consultas KPI |

---

## Documentación e informes

- [`docs/PROJECT_OVERVIEW.md`](docs/PROJECT_OVERVIEW.md) — objetivo y alcance
- [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md) — componentes y flujos
- [`docs/ROADMAP.md`](docs/ROADMAP.md) — fases y dependencias
- [`docs/TECH_STACK.md`](docs/TECH_STACK.md) — tecnologías y alternativas
- [`reports/dataset_audit_initial.md`](reports/dataset_audit_initial.md) — auditoría inicial
- [`reports/data_dictionary.md`](reports/data_dictionary.md) · [`reports/canonical_schema.md`](reports/canonical_schema.md)
- [`reports/profile_all_files.csv`](reports/profile_all_files.csv) · [`reports/profile_summary.md`](reports/profile_summary.md)
- [`reports/sensor_equivalence.csv`](reports/sensor_equivalence.csv) · [`reports/pilot_variables.md`](reports/pilot_variables.md)
- [`reports/loto_report.md`](reports/loto_report.md) · [`reports/loto_rolling_report.md`](reports/loto_rolling_report.md) · [`reports/cross_farm_summary.md`](reports/cross_farm_summary.md)
- [`reports/model_comparison.md`](reports/model_comparison.md) · [`reports/spark_batch_report.md`](reports/spark_batch_report.md)

---

## Decisiones y principios

**Confirmadas**
- Dataset solo en local/Colab, con opción de S3/MinIO.
- FastAPI en Docker para el MVP (sin hosting administrado aún).
- Medallion en S3 (local: `data/lake/`), MLflow y Power BI.
- Prevención estricta de data leakage: splits temporales y LOTO.

**Provisionales / pendientes de validación**
- Evidently AI para monitoreo, SageMaker/ECS para despliegue cloud.
- Extensión de equivalencia de sensores a todos los pares.
- Métrica CARE de los autores del dataset (pendiente de reproducir).

**Principios:** separación de responsabilidades · incrementalidad · reproducibilidad · calidad de datos · sin credenciales en el repositorio.

---

## Próximos pasos

1. Extender Bronze/Silver/Gold a Farms B y C y añadir data quality checks en Spark.
2. Completar Phase 4 con Spark Structured Streaming sobre Kafka.
3. Conectar prediction results al Data Warehouse y construir dashboards Power BI (Phase 7).
4. Infraestructura como código (Terraform) y CI/CD (GitHub Actions) para AWS (Phase 8).

---

**Repositorio:** https://github.com/ing-pedro-748/Industrial_IoT_Predictive_Maintenance_Platform
