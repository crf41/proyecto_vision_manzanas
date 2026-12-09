# Sistema de detección y segmentación de manzanas

Proyecto final de la asignatura **Visión por Computador I** del Grado en Ingeniería en Inteligencia Artificial de la Universidad de Alicante, curso 2026/2027.

## Descripción del proyecto

El objetivo de este proyecto es desarrollar un sistema de visión por computador capaz de identificar y segmentar las manzanas del árbol situado frente a un robot, diferenciándolas del resto de elementos del entorno. El sistema está orientado a la automatización de tareas agrícolas, especialmente a la recolección de fruta mediante robots.

El proyecto se divide en tres fases principales: preprocesamiento, segmentación y evaluación.

## Conjunto de datos

Para el desarrollo del proyecto se dispone de 100 imágenes de manzanos con sus correspondientes máscaras de referencia. Las imágenes presentan distintas condiciones de iluminación, tonalidades de las manzanas, tamaños y niveles de dificultad.

Además, se utiliza un conjunto de test externo formado por 30 imágenes para evaluar la capacidad de generalización de las técnicas implementadas.

## 1. Preprocesamiento

En esta fase se prueban diferentes técnicas de procesamiento de imágenes con el objetivo de facilitar la separación de las manzanas respecto al fondo:

- Filtros de suavizado: media, gaussiano, mediana y bilateral.
- Transformaciones de luminosidad: gamma, logarítmica y contraste por tramos.
- Ecualización del histograma y CLAHE.
- Extracción de canales de diferentes espacios de color.
- Combinaciones de técnicas.
- Realce de color y formas.

La selección del preprocesamiento se realiza mediante un análisis visual y una evaluación cuantitativa utilizando GMM (Gaussian Mixture Model) de forma no supervisada. El agrupamiento se realiza de forma independiente para cada imagen, utilizando las máscaras de referencia únicamente para calcular las métricas de evaluación.

La técnica seleccionada es la combinación del **filtro de media con el realce de color y formas**, al obtener los mejores resultados durante la selección del preprocesamiento.

## 2. Segmentación

Se implementan diferentes técnicas de segmentación para comparar su capacidad de identificar los píxeles de manzana y diferenciarlos del fondo.

### Técnicas principales de segmentación

- Umbralización global.
- Umbralización de Otsu.
- Umbralización adaptativa por media.
- Umbralización adaptativa gaussiana.
- Umbralización iterativa.
- Multi-Otsu.
- Crecimiento de regiones.
- Watershed.
- Mean Shift.
- Gaussian Mixture Model (GMM).
- K-means.

Las nueve primeras técnicas permiten segmentar las imágenes sin necesidad de realizar un entrenamiento previo. En el caso de GMM y K-means, se utiliza la información de las máscaras de entrenamiento para ajustar las distribuciones gaussianas y los centroides correspondientes a las clases de manzana y fondo, respectivamente.

### Comparación adicional con modelos de aprendizaje automático

Como ampliación del trabajo, también se estudian tres modelos de aprendizaje automático para comparar sus resultados con los de las técnicas principales:

- Random Forest (RF).
- Support Vector Machine (SVM).
- K-Nearest Neighbors (KNN).

Se utiliza Optuna para ajustar los parámetros de las catorce técnicas, buscando maximizar el F1 medio sobre las 20 imágenes de validación.

Finalmente, se guardan las configuraciones seleccionadas para las técnicas que no requieren entrenamiento. Los métodos GMM, K-means, Random Forest, SVM y KNN se ajustan con las 100 imágenes de selección y se guardan junto con sus configuraciones para su posterior evaluación.

## 3. Evaluación

En esta fase se aplican los catorce métodos sobre las 30 imágenes del conjunto de test externo, utilizando el preprocesamiento y las configuraciones seleccionadas en las fases anteriores. Posteriormente, se comparan las máscaras obtenidas con las máscaras de referencia.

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

También se generan gráficos comparativos y matrices de confusión para analizar los resultados y los errores cometidos por las distintas técnicas.

## Resultados

Las siguientes tablas recogen los valores medios de F1 obtenidos durante la validación y la evaluación sobre el conjunto de test.

### Técnicas principales de segmentación

| Técnica | F1 validación | F1 test |
|---|---:|---:|
| GMM | **0.5765** | **0.3651** |
| K-means | 0.5161 | 0.2751 |
| Umbralización global | 0.4495 | 0.2122 |
| Crecimiento de regiones | 0.3934 | 0.1957 |
| Adaptativa gaussiana | 0.2148 | 0.1462 |
| Adaptativa por media | 0.2144 | 0.0878 |
| Otsu | 0.1388 | 0.0789 |
| Umbralización iterativa | 0.1384 | 0.0784 |
| Multi-Otsu | 0.1700 | 0.0641 |
| Mean Shift | 0.1324 | 0.0618 |
| Watershed | 0.1068 | 0.0384 |

### Modelos de la comparación adicional

| Modelo | F1 validación | F1 test |
|---|---:|---:|
| SVM | **0.6646** | **0.3336** |
| KNN | 0.6315 | 0.3319 |
| Random Forest | 0.6540 | 0.2859 |

GMM se selecciona como técnica principal del proyecto por obtener el mayor F1 entre las técnicas principales tanto durante la validación como en el conjunto de test.

Entre las técnicas que no requieren entrenamiento previo, destacan la umbralización global y el crecimiento de regiones.

Los resultados muestran las dificultades que presentan todas las técnicas para generalizar ante imágenes con diferentes condiciones de iluminación, tonalidades de las manzanas y características del entorno.

## Ejecución del proyecto

El proyecto se organiza en tres notebooks, que deben ejecutarse en el siguiente orden:

1. `Preprocesamiento.ipynb`: implementación, comparación y selección de las técnicas de preprocesamiento.
2. `Segmentacion.ipynb`: implementación y optimización de las técnicas de segmentación, ajuste de los métodos que requieren entrenamiento y guardado de las configuraciones seleccionadas.
3. `Evaluacion.ipynb`: evaluación de los métodos sobre el conjunto de test externo.

Si los métodos que requieren entrenamiento ya están ajustados y guardados en la carpeta `modelos_finales` y se dispone de las configuraciones de las técnicas restantes en `resultados_tradicionales`, se puede ejecutar directamente el notebook de evaluación, siempre que se disponga de las imágenes y máscaras de test.

## Autoras

- Sara Mora García
- Celia Ribes

Universidad de Alicante — Escuela Politécnica Superior.

Grado en Ingeniería en Inteligencia Artificial.