# Telecom X – Análisis de Evasión de Clientes (Churn) - PARTE 2

## Resumen del Proyecto

Esta segunda etapa del proyecto **Telecom X** se centra en el **análisis exploratorio de datos y el desarrollo de modelos de predicción de churn**, con el objetivo de identificar los factores que influyen en la cancelación de los servicios por parte de los clientes.

### ¿De qué trata esta parte del proyecto?

En esta fase se trabaja con el dataset previamente limpiado para:

* Analizar la relación entre las variables del dataset y la evasión de clientes.
* Identificar qué características de los clientes influyen más en el churn.
* Preparar los datos para entrenar modelos de predicción.
* Construir modelos de machine learning que permitan predecir si un cliente abandonará el servicio.

El análisis incluye el estudio de variables numéricas y categóricas, así como la evaluación de su impacto en la evasión de clientes.

### ¿Qué busca el análisis?

El análisis realizado tiene como objetivos principales:

* Explorar la relación entre variables mediante análisis de correlación.
* Analizar el comportamiento del churn según diferentes categorías de clientes.
* Identificar variables estadísticamente significativas mediante pruebas como **Chi-cuadrado**.
* Preparar los datos para el entrenamiento de modelos predictivos.
* Evaluar el desempeño de distintos modelos de clasificación para predecir churn.

### Procesos principales realizados

Durante el desarrollo del notebook se realizan los siguientes procesos:

* Eliminación de columnas irrelevantes del dataset.
* Corrección y estandarización de valores en variables categóricas.
* Análisis exploratorio de datos (EDA).
* Cálculo de correlaciones entre variables numéricas.
* Análisis de churn por categorías de clientes.
* Selección de variables relevantes mediante pruebas estadísticas.
* División de los datos en conjuntos de entrenamiento y prueba.
* Codificación de variables categóricas mediante **One-Hot Encoding**.
* Entrenamiento de modelos de machine learning.

### Modelos utilizados

En esta etapa se implementan diferentes modelos de clasificación para predecir la evasión de clientes:

* **Regresión Logística**
* **Random Forest**

Posteriormente, los modelos son evaluados utilizando métricas de clasificación para analizar su capacidad de predicción.

### ¿Cómo usar el proyecto?

Para utilizar esta parte del proyecto se deben seguir los siguientes pasos:

1. Abrir el archivo **Telecom_X_parte_2.ipynb** en Jupyter Notebook, JupyterLab o Google Colab.
2. Asegurarse de contar con el dataset procesado generado en la primera parte del proyecto.
3. Ejecutar las celdas del notebook en orden para realizar:

   * El análisis exploratorio de los datos.
   * La preparación de los datos para modelado.
   * El entrenamiento de los modelos de predicción.
   * La evaluación de los resultados obtenidos.

El resultado final permite identificar variables relevantes para el churn y evaluar modelos que pueden ser utilizados para anticipar la evasión de clientes.
