README.md – Lab 04: Procesamiento de Datos COVID-19 con PySpark

ST0263 – Tópicos Especiales en Telemática

Laboratorio 04 – Análisis y Procesamiento de Datos COVID-19
Profesor: Edwin Nelson Montoya Munera
Autor: Yasir Enrique Blandon Varela
GitHub: [Yblandonv](https://github.com/Yblandonv)

## 1. Ejecución de notebooks previos

Antes de iniciar el análisis COVID-19, se ejecutaron todos los notebooks del directorio 03-spark en los diferentes entornos, como preparación para los laboratorios:

### 1.1 Notebooks ejecutados

* Data_processing_using_PySpark.ipynb

* EMR con datos en AWS S3

* Google Colab con datos en Google Drive

* Google Colab con datos en AWS S3

* spark_colab_ejercicios.ipynb

* EMR con datos en AWS S3

* Google Colab con datos en Google Drive

* wordcount-spark.ipynb

* wordcount-spark-colab.ipynb

* Google Colab

* wc-pyspark.py

* Nodo master de EMR

### 1.2 Evidencia de ejecución

Se adjuntaron los notebooks con resultados ejecutados celda por celda en cada uno de los entornos requeridos.

En caso de fallas o imposibilidad de ejecución completa, se tomaron pantallazos como evidencia.

## 2. Objetivo del laboratorio

El propósito del Lab 04 es aplicar técnicas de procesamiento de datos masivos utilizando Apache Spark y PySpark para analizar datasets de COVID-19 en Colombia. Se busca que los estudiantes:

Comprendan la manipulación de grandes volúmenes de datos usando DataFrames y SparkSQL.

Realicen análisis estadístico y categórico de los casos de COVID-19.

Almacenen resultados procesados en CSV y Parquet, tanto en Google Drive como en AWS S3.

Apliquen conceptos de filtrado, agregación y transformación de datos en un entorno distribuido.

## 3. Datos utilizados

Los datasets se encuentran en la carpeta datasets/covid19/:

Casos_positivos_de_COVID-19_en_Colombia-1K.csv (1.000 registros)

Casos_positivos_de_COVID-19_en_Colombia-100K.csv (100.000 registros)

### Columnas relevantes del CSV:

fecha reporte web, ID de caso, Fecha de notificación, Nombre departamento, Nombre municipio, Edad, Unidad de medida de edad, Sexo, Tipo de contagio, Ubicación del caso, Estado, Recuperado, Pertenencia étnica, entre otras.

## 4. Entornos de ejecución

Se realizaron pruebas y procesamiento en:

### 4.1 Google Colab

Montaje de Google Drive para acceder a los datasets.

Instalación de Java 17, PySpark y FindSpark.

Inicialización de SparkSession y SparkContext.

Lectura de CSV desde Google Drive en DataFrame covid.

### 4.2 AWS EMR / JupyterHub

Conexión directa a S3 (yasirblandon-datalake) usando Spark con configuraciones fs.s3a.access.key, fs.s3a.secret.key y fs.s3a.session.token.

El SparkSession ya viene preconfigurado en los notebooks de EMR.

Lectura de CSV desde S3 en DataFrame covid.

## 5. Procesamiento básico de datos con DataFrames

### Operaciones realizadas:

Eliminación de columnas irrelevantes.

Creación de columnas adicionales según necesidad (por ejemplo, categorización de edades).

Filtrado de registros relevantes (por departamento, sexo, estado de caso, etc.).

Agrupaciones y agregaciones para análisis categórico.

### Ejemplos:

Filtrar casos por departamento
df_filtrado = covid.filter(covid['Nombre departamento'] == 'Cundinamarca')

Agrupar por sexo y contar casos
df_sexo = covid.groupBy("Sexo").count()

## 6. Análisis con SparkSQL

Se registró el DataFrame covid como vista temporal:

covid.createOrReplaceTempView("covid")


### Consultas realizadas:

* Top 10 departamentos con más casos.

* Top 10 ciudades con más casos.

* Top 10 días con más casos.

* Distribución de casos por edades.

* Pregunta propia: número de casos por tipo de contagio.

## 7. Guardado de resultados

Los resultados se almacenaron en CSV y Parquet, en subcarpetas separadas:

### 7.1 Google Colab
csv_dir = "/content/gdrive/MyDrive/out/df_csv"
parquet_dir = "/content/gdrive/MyDrive/out/df_parquet"

Ejemplo: departamentos
df_departamentos.coalesce(1).write.format("csv").option("header","true").mode("overwrite").save(csv_dir + "/departamentos")
df_departamentos.write.format("parquet").mode("overwrite").save(parquet_dir + "/departamentos")

### 7.2 AWS S3
csv_dir_s3 = "s3a://yasirblandon-datalake/out/df_csv"
parquet_dir_s3 = "s3a://yasirblandon-datalake/out/df_parquet"

Ejemplo: departamentos
df_departamentos.coalesce(1).write.format("csv").option("header","true").mode("overwrite").save(csv_dir_s3 + "/departamentos")
df_departamentos.write.format("parquet").mode("overwrite").save(parquet_dir_s3 + "/departamentos")


Se aplicó este método a todas las preguntas de negocio, tanto para DataFrames como SparkSQL.

## 8. Resultados obtenidos

* 10 departamentos con más casos de COVID-19.

* 10 ciudades con más casos de COVID-19.

* 10 días con más casos.

* Distribución de casos por edades.

* Casos por tipo de contagio (pregunta propia).

* Resultados disponibles en Google Drive y S3, en CSV y Parquet, organizados por subcarpeta y tipo de análisis.

## 9. Conclusiones

* PySpark permite procesar grandes volúmenes de datos de manera eficiente.

* Combinación de DataFrames y SparkSQL facilita consultas programáticas y declarativas.

* El análisis permitió identificar patrones relevantes en la distribución de casos COVID-19 por departamento, ciudad, día y edad.

* Almacenamiento en CSV y Parquet asegura compatibilidad y facilita análisis posteriores.

* La ejecución de notebooks previos validó correctamente el entorno y los procedimientos de análisis distribuido.

## 10. Estructura de archivos del laboratorio

```text
lab04-covid19/
│
├── 03-spark/                      ← Notebooks de preparación ejecutados
│     ├── Data_processing_using_PySpark.ipynb
│     ├── spark_colab_ejercicios.ipynb
│     ├── wordcount-spark.ipynb
│     ├── wordcount-spark-colab.ipynb
│     └── wc-pyspark.py
│
├── lab04-covid19-colab.ipynb       ← Notebook ejecutado en Google Colab
├── lab04-covid19-emr.ipynb         ← Notebook ejecutado en EMR / JupyterHub
├── datasets/                       ← CSV con datos de COVID-19
│     ├── Casos_positivos_de_COVID-19_en_Colombia-1K.csv
│     └── Casos_positivos_de_COVID-19_en_Colombia-100K.csv
├── out/                            ← Resultados procesados
│     ├── df_csv/
│     └── df_parquet/
└── README.md                        ← Documentación completa del laboratorio
```


## Laboratorio completado

Todos los notebooks se ejecutaron correctamente en Google Colab y AWS EMR / JupyterHub, con resultados consistentes y completos en los formatos requeridos. Los notebooks, resultados y evidencia están organizados en el repositorio GitHub del autor.