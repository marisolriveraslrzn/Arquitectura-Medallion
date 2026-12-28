🚀 Pipeline ETL End-to-End con PySpark y Delta Lake (Arquitectura Medallion)

![Portada del proyecto](./assets/cover_medallion_etl.jpg)

![Python](https://img.shields.io/badge/Python-3.10+-3776AB?style=for-the-badge&logo=python&logoColor=white)
![PySpark](https://img.shields.io/badge/PySpark-Spark%20SQL-E25A1C?style=for-the-badge&logo=apachespark&logoColor=white)
![Delta Lake](https://img.shields.io/badge/Delta%20Lake-ACID%20%26%20Time%20Travel-003366?style=for-the-badge)
![Google Colab](https://img.shields.io/badge/Google%20Colab-Databricks%20Compatible-F9AB00?style=for-the-badge&logo=googlecolab&logoColor=white)

Pipeline de datos escalable diseñado bajo la **Arquitectura Medallion (`Bronze → Silver → Gold`)**, utilizando **PySpark**, **Spark SQL** y **Delta Lake**. El proyecto transforma datos crudos de e-commerce con anomalías reales en tablas analíticas listas para negocio, con soporte de transacciones ACID, trazabilidad y *Time Travel*.

---

## 🎯 ¿Qué problema resuelve?

En entornos reales, los datos rara vez llegan listos para analizar: suelen contener **registros duplicados**, **valores nulos en campos críticos**, **inconsistencias de formato** y **valores numéricos inválidos** (como cantidades negativas).

Este pipeline automatiza el ciclo de vida del dato separando responsabilidades en tres capas:
1. **Ingesta trazable (Bronze):** Conserva el dato tal como llegó junto con metadatos de auditoría.
2. **Limpieza y validación declarativa (Silver):** Aplica reglas de calidad, deduplicación y estandarización.
3. **Analítica lista para negocio (Gold):** Genera KPIs y rankings utilizando **Spark SQL** (`CTEs` y *Window Functions*).

---

## 🗂️ Arquitectura del Pipeline (Medallion)

| Capa | Tabla | Transformaciones principales | Formato |
| :--- | :--- | :--- | :--- |
| **🥉 Bronze** | `bronze_ventas_raw` | Ingesta cruda sin alterar los datos originales + columnas de auditoría (`ingestion_timestamp`, `source_system`). | Delta |
| **🥈 Silver** | `silver_ventas_limpias` | Eliminación de duplicados, filtro de nulos y cantidades `<= 0`, normalización de texto (`completado`), casteo de fechas y cálculo de `ingreso_total` y `anio_mes`. | Delta |
| **🥇 Gold 1** | `gold_resumen_mensual` | KPIs mensuales: total de órdenes, unidades vendidas, ingresos, ticket promedio y variación mes a mes con `LAG()`. | Delta |
| **🥇 Gold 2** | `gold_top_productos` | Ranking de productos por categoría según ingresos utilizando `DENSE_RANK()`. | Delta |

---

## ⚙️ Estructura del Repositorio

```text
├── notebooks/
│   └── etl_medallion_pyspark_delta.ipynb   # Notebook completo paso a paso (Colab / Databricks)
├── presentation/
│   └── medallion_etl_presentation.html     # Dashboard y presentación interactiva del flujo ETL
├── assets/
│   └── cover_medallion_etl.jpg             # Portada del proyecto
└── README.md
