# Proyecto: Detección de Uso Problemático de Internet (PIU)

Este repositorio documenta el proyecto de analítica y modelado para detectar y comprender el Uso Problemático de Internet (PIU) a partir de datos clínicos, demográficos, de actividad física y sueño. El trabajo sigue el entregable “Segunda-entrega.pdf” e integra un proceso ETL de ingeniería de características, un análisis exploratorio profundo (EDA) y experimentos de modelado supervisado.

- Documento guía principal: `pdf-docs/Segunda-entrega.pdf`
- ETL y creación de variables: `etl/feature_engineering_py.ipynb`
- Flujo E2E de EDA + Modelado: `predictions/EDA_PIU_Proyecto_Maestria_con_Modelado_FIXED.ipynb`

---

## 1. Contexto y Objetivos

El PIU (Problematic Internet Use) es un fenómeno con implicaciones en la salud mental y el desempeño cotidiano. El objetivo de este proyecto es:

- Explorar y limpiar los datos, entendiendo la distribución de la variable objetivo (SII/PIU) y sus determinantes potenciales.
- Construir un pipeline reproducible de ETL que transforme datos crudos en un conjunto de características de alta calidad.
- Entrenar y comparar modelos supervisados para predecir PIU y entender qué variables aportan más a la predicción.
- Comunicar hallazgos accionables para investigación y/o intervención.

Este README resume el entregable “Segunda-entrega”, resalta la importancia del ETL y presenta el flujo completo consolidado en el notebook de proyecto.

---

## 2. Estructura del Repositorio

- `etl/`
  - `feature_engineering_py.ipynb`: Notebook de ingeniería de características (ETL).
  - Archivos `train.csv`, `test.csv` y sus correspondientes `*_features.csv` generados.
- `predictions/`
  - `EDA_PIU_Proyecto_Maestria_con_Modelado_FIXED.ipynb`: Notebook principal con EDA + Modelado.
  - Figuras 01–12 usadas para ilustrar hallazgos y resultados.
  - Salidas de modelado: mejores hiperparámetros, ranking de variables y comparación de modelos.
- `pdf-docs/`
  - `Segunda-entrega.pdf`: Documento de referencia de la entrega 2.
  - Otros documentos de apoyo (HTML/DOCX) del EDA.
- Archivos auxiliares en la raíz: diccionario de datos (`data_dictionary_categorizado.*`), conjuntos de características (`train_features.csv`, `test_features.csv`) y resultados agregados.

---

## 3. Importancia del ETL (feature_engineering_py.ipynb)

El ETL es el corazón del proyecto. Su propósito es convertir datos heterogéneos, con valores faltantes, escalas distintas y variables con ruido, en un conjunto de características robusto y listo para el modelado. Concretamente, el notebook `etl/feature_engineering_py.ipynb`:

1. Integra varias fuentes y estructuras de datos (demografía, salud física, fitness, actividad/sueño, etc.).
2. Gestiona valores faltantes con estrategias consistentes (imputación informada y/o basada en datos).
3. Normaliza, transforma y codifica variables categóricas de forma reproducible.
4. Genera variables derivadas (features) con base clínica y de dominio, aumentando el poder predictivo.
5. Separa y garantiza la correcta alineación de train/test para evitar fugas de información (data leakage).
6. Produce `train_features.csv` y `test_features.csv`, que sirven de insumo directo para el notebook de modelado.

¿Por qué es crítico?
- Calidad adentro, calidad afuera: los modelos solo son tan buenos como las variables que reciben.
- Reproducibilidad: el mismo pipeline aplicado hoy producirá el mismo dataset de entrada mañana.
- Trazabilidad: cada transformación queda documentada, facilitando auditoría e iteración.

Para más detalle conceptual, ver `features-eng.pdf` y el `analisis-del-dominio.pdf` en la raíz del proyecto.

---

## 4. Flujo del Proyecto E2E (EDA + Modelado)

El notebook `predictions/EDA_PIU_Proyecto_Maestria_con_Modelado_FIXED.ipynb` concentra el EDA y los experimentos de modelado, partiendo de los datasets transformados por el ETL. El flujo general es:

1. Carga de `train_features.csv` y `test_features.csv` generados por ETL.
2. Análisis exploratorio: distribución de la variable objetivo, valores faltantes, correlaciones, y relación entre dominios (demográfico, salud física, fitness, composición corporal, actividad física, sueño, actigrafía) y el SII.
3. Selección y comparación de modelos (p. ej., árboles, ensembles, métodos lineales regularizados), con validación cruzada y búsqueda de hiperparámetros.
4. Evaluación de desempeño con métricas apropiadas y análisis de importancia de variables.
5. Generación de artefactos: mejores hiperparámetros, ranking de variables, y cuadro comparativo de modelos.

---

## 5. Hallazgos Clave e Ilustraciones

A continuación se listan las figuras generadas en `predictions/`, referidas durante el análisis y que apoyan el documento de la segunda entrega:

1. Distribución de la variable objetivo (SII/PIU)

![01_distribucion_target_sii](predictions/01_distribucion_target_sii.png)

2. Panorama de valores faltantes y completitud de datos

![02_valores_faltantes](predictions/02_valores_faltantes.png)

3. Relación de variables demográficas con SII

![03_demograficos_vs_sii](predictions/03_demograficos_vs_sii.png)

4. Salud física y su asociación con SII

![04_salud_fisica_vs_sii](predictions/04_salud_fisica_vs_sii.png)

5. Condición física (fitness) y SII

![05_fitness_vs_sii](predictions/05_fitness_vs_sii.png)

6. Composición corporal y su relación con SII

![06_composicion_corporal_vs_sii](predictions/06_composicion_corporal_vs_sii.png)

7. Actividad física (PAQ) vs SII

![07_actividad_fisica_paq_vs_sii](predictions/07_actividad_fisica_paq_vs_sii.png)

8. Sueño (SDS) vs SII

![08_sueno_sds_vs_sii](predictions/08_sueno_sds_vs_sii.png)

9. Actigrafía vs SII

![09_actigrafia_vs_sii](predictions/09_actigrafia_vs_sii.png)

10. Correlaciones entre top variables

![10_correlaciones_top_variables](predictions/10_correlaciones_top_variables.png)

11. Ranking de variables (importancias / relevancia para el modelo)

![11_ranking_variables](predictions/11_ranking_variables.png)

12. Comparación de modelos (métricas en validación)

![12_comparacion_modelos](predictions/12_comparacion_modelos.png)

Los artefactos de soporte incluyen:
- `predictions/variable_ranking.csv`
- `predictions/model_comparison_results.csv`
- `predictions/best_hyperparameters.txt`
- `predictions/variables_recomendadas.txt`

---

## 6. Datos y Diccionario

- Datasets transformados por el ETL (para modelado):
  - `train_features.csv` (raíz y en `predictions/`)
  - `test_features.csv` (raíz y en `predictions/`)
- Diccionario de datos categorizado:
  - `data_dictionary_categorizado.xlsx` y `data_dictionary_categorizado.csv` (raíz y en `predictions/`)

Estos archivos ayudan a interpretar cada variable y su rol en el pipeline.

---

## 7. Cómo Reproducir

Requisitos sugeridos:
- Python 3.9+ y un entorno virtual.
- Librerías típicas de ciencia de datos (pandas, numpy, scikit-learn, matplotlib/seaborn, jupyter, etc.).

Pasos:
1. Abrir y ejecutar `etl/feature_engineering_py.ipynb` para generar/actualizar `train_features.csv` y `test_features.csv`.
2. Abrir y ejecutar `predictions/EDA_PIU_Proyecto_Maestria_con_Modelado_FIXED.ipynb` para reproducir EDA, entrenamiento y figuras (01–12).
3. Consultar artefactos producidos en `predictions/` para resultados y trazabilidad del modelado.

Nota: Si ya están disponibles `*_features.csv` en la raíz o en `predictions/`, puede iniciar directamente desde el notebook de EDA + Modelado.

---

## 8. Métricas, Interpretabilidad y Selección de Modelo

- El cuadro de comparación de modelos (Figura 12) guía la selección del estimador final con base en métricas (precisión, AUC, F1, etc., según lo experimentado en el notebook).
- La importancia de variables (Figura 11) y el mapa de correlaciones (Figura 10) informan interpretabilidad y posibles redundancias.
- Los mejores hiperparámetros (`best_hyperparameters.txt`) documentan la configuración del modelo seleccionado.

---

## 9. Recomendaciones, Limitaciones y Próximos Pasos

- Recomendaciones: priorizar variables con alta señal e impacto interpretado desde dominio; revisar potenciales interacciones y efectos no lineales.
- Limitaciones: posibles sesgos de muestreo, medición y autocorrelaciones temporales; dependencia de calidad de sensores y autorreporte.
- Próximos pasos: validación externa, ajuste fino con nuevas cohortes, y despliegue de un pipeline automatizado (batch/online) con monitoreo de deriva.

---

## 10. Referencias

- Segunda entrega del proyecto: `pdf-docs/Segunda-entrega.pdf`
- EDA formateado (apoyo): `pdf-docs/EDA_Proyecto_PIU_Maestria_ACTUALIZADO_FORMATTED.docx`
- Versión HTML del EDA: `pdf-docs/EDA_PIU_Proyecto_Maestria_con_Modelado_FIXED (1).html`
- Ingeniería de características (conceptos): `features-eng.pdf`
- Análisis del dominio: `analisis-del-dominio.pdf`
- Notebooks principales: `etl/feature_engineering_py.ipynb`, `predictions/EDA_PIU_Proyecto_Maestria_con_Modelado_FIXED.ipynb`

---

## 11. Contacto

Para dudas o sugerencias, por favor crear un issue o contactar a los autores del proyecto dentro de la Maestría ICESI.
