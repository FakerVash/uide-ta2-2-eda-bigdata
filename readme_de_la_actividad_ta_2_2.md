# Actividad TA-2.2: Análisis Exploratorio Documentado (EDA) y Demostración de *The Memory Wall*

- **Institución:** Universidad Internacional del Ecuador (UIDE) — Campus Loja
- **Facultad / Escuela:** Facultad de Ciencias Técnicas · Escuela de Ciencias de la Computación
- **Asignatura:** Big Data
- **Docente:** Mgtr. Daniel Alexander Patiño Vásquez
- **Hito / Aporte:** Hito 2 del Proyecto Integrador (*SOC Inteligente*) · Gestión de Trabajo Autónomo (Parcial 1)
- **Repositorio:** `https://github.com/FakerVash/uide-ta2-2-eda-bigdata.git`

## Integrantes

1. **Osyual Yoel Macas Montoya** (`@FakerVash`)
2. **Luis Eduardo Poma Medina**

## Dataset y Entorno de Ejecución

- **Corpus oficial:** Microsoft GUIDE — *Microsoft Security Incident Prediction* (Scott et al., 2024), disponible en Kaggle: `https://www.kaggle.com/datasets/Microsoft/microsoft-security-incident-prediction`
- **Archivo auditado en el EDA:** `GUIDE_Test.csv` (`4,147,992` filas × `46` columnas, `1,037.56 MB` / `1.013 GB` en disco)
- **Proyección de escalabilidad (Fase I — Semana 05):** `GUIDE_Train.csv` (`9,516,837` filas, `~2.45 GB` en disco) hacia Apache Spark DataFrames en Databricks
- **Entorno de ejecución:** Google Colab (`Python 3.13.18`, `Pandas 2.2.3`, `NumPy 2.4.6`, `SciPy`, `Matplotlib`, `Seaborn`, `psutil`)

## Contenido del Repositorio

- `TA-2.2_EDA_Documentado_UIDE.pdf` — Informe técnico documentado (3 a 5 páginas) con las seis secciones obligatorias de la rúbrica, perfilado univariado, auditoría de valores nulos (`MAR`/`MNAR` y $V$ de Cramér), relaciones multivariadas, detección de *outliers* (`IQR` y `Z-score`), demostración cuantitativa de *The Memory Wall* y dictamen hacia Apache Spark.
- `TA2_2_EDA_MemoryWall_GUIDE_Colab (1).ipynb` — Cuaderno reproducible con código y salidas ejecutadas para cada etapa del análisis.
- `tabla_perfilado_univariado_abedjan.csv` — Diccionario y perfilado univariado exportado desde el cuaderno bajo la taxonomía de Abedjan et al. (2015).
- `README.md` — Documentación general del repositorio y guía de reproducción.

> **Nota:** Los archivos de datos masivos (`GUIDE_Test.csv` y `GUIDE_Train.csv`) no se almacenan en este repositorio; el cuaderno los descarga o localiza automáticamente mediante `kagglehub` o Google Drive.

## Reproducibilidad

1. Abre `TA2_2_EDA_MemoryWall_GUIDE_Colab (1).ipynb` en Google Colaboratory.
2. Verifica que `USAR_GOOGLE_DRIVE = False` (o configura `RUTA_EN_DRIVE` si prefieres cargar el CSV desde tu Drive) y asegúrate de contar con acceso a Kaggle para descargar el dataset oficial.
3. Ejecuta las celdas en orden secuencial para replicar las métricas de perfilado, nulos, correlaciones, *outliers* y consumo de memoria.