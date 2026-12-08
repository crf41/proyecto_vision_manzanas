# Sistema de detección y segmentación de manzanas

Proyecto final de la asignatura **Visión por Computador I** del Grado en Ingeniería en Inteligencia Artificial de la Universidad de Alicante, curso 2026/2027.

## Descripción del proyecto

El objetivo de este proyecto es desarrollar un sistema de visión por computador capaz de identificar y segmentar las manzanas del árbol situado frente a un robot, diferenciándolas del resto de elementos del entorno. El sistema está orientado a la automatización de tareas agrícolas, especialmente a la recolección de fruta mediante robots.

El proyecto se divide en tres fases principales: preprocesamiento, segmentación y evaluación.

## Conjunto de datos

Para el desarrollo del proyecto se dispone de 100 imágenes de manzanos con sus correspondientes máscaras de referencia. Las imágenes presentan distintas condiciones de iluminación, tonalidades de las manzanas, tamaños y niveles de dificultad.

Además, se utiliza un conjunto de test externo para evaluar la capacidad de generalización de las técnicas implementadas.

## 1. Preprocesamiento

En esta fase se prueban diferentes técnicas de procesamiento de imágenes con el objetivo de facilitar la separación de las manzanas respecto al fondo:

- Filtros de suavizado: media, gaussiano, mediana y bilateral.
- Transformaciones de luminosidad: gamma, logarítmica y contraste por tramos.
- Ecualización del histograma y CLAHE.
- Extracción de canales de diferentes espacios de color.
- Combinaciones de técnicas.
- Realce de color y formas.

La selección del preprocesamiento se realiza mediante una evaluación cuantitativa utilizando Random Forest.

La técnica seleccionada es la combinación del **filtro de media con el realce de color y formas**, al obtener los mejores resultados medios de IoU y Dice durante la selección del preprocesamiento.

## 2. Segmentación

Se implementan diferentes técnicas de segmentación para comparar su capacidad de identificar los píxeles de manzana.

### Métodos tradicionales

- Umbralización global.
- Umbralización de Otsu.
- Umbralización adaptativa por media.
- Umbralización adaptativa gaussiana.
- Umbralización iterativa.
- Multi-Otsu.
- Crecimiento de regiones.
- Watershed.
- Mean Shift.

### Modelos de aprendizaje automático

- Random Forest (RF).
- Support Vector Machine (SVM).
- K-Nearest Neighbors (KNN).
- Gaussian Mixture Model (GMM).
- K-means.

Se utiliza Optuna para ajustar los hiperparámetros de los cinco modelos y de tres técnicas de umbralización, buscando maximizar el F1 medio sobre el conjunto de validación.

Finalmente, los cinco modelos se entrenan con las 100 imágenes de selección y se guardan junto con sus configuraciones para su posterior evaluación.

## 3. Evaluación

En esta fase se aplican los métodos optimizados sobre las imágenes del conjunto de test externo y se comparan las máscaras obtenidas con las máscaras de referencia.

Las métricas utilizadas son:

- Exactitud (Accuracy).
- Precisión (Precision).
- Sensibilidad (Recall).
- Especificidad.
- Tasa de falsos positivos (FPR).
- Intersection over Union (IoU).
- F1-score.
- Coeficiente Dice.
- Distancia de Hausdorff.

También se generan gráficos comparativos y matrices de confusión.

## Resultados

La siguiente tabla recoge los valores medios de F1 obtenidos durante el entrenamiento y la evaluación en test.

| Técnica | F1 validación | F1 test |
|---|---:|---:|
| GMM | 0.5765 | **0.3651** |
| SVM | **0.6646** | 0.3336 |
| KNN | 0.6315 | 0.3319 |
| Random Forest | 0.6551 | 0.2832 |
| K-means | 0.5161 | 0.2751 |
| Umbralización global | 0.3762 | 0.0987 |
| Adaptativa por media | 0.2144 | 0.0878 |
| Adaptativa gaussiana | 0.2074 | 0.0809 |

SVM obtiene los mejores resultados durante la validación, mientras que GMM obtiene el mayor F1 en test.

Los resultados muestran las dificultades que presentan las técnicas para generalizar ante imágenes con diferentes condiciones de iluminación, colores y características del entorno.


## Ejecución del proyecto

El proyecto se organiza en tres notebooks, que deben ejecutarse en el siguiente orden:

1. `Preprocesamiento.ipynb`: implementación, comparación y selección de las técnicas de preprocesamiento.
2. `Segmentacion.ipynb`: implementación, entrenamiento y optimización de las técnicas de segmentación.
3. `Evaluacion.ipynb`: evaluación de los métodos sobre el conjunto de test externo.

Si los modelos ya están entrenados y guardados en la carpeta `modelos_finales`, se puede ejecutar directamente el notebook de evaluación, siempre que se disponga de las imágenes y máscaras de test.

## Autoras

- Sara Mora García
- Celia Ribes

Universidad de Alicante — Escuela Politécnica Superior.

Grado en Ingeniería en Inteligencia Artificial.