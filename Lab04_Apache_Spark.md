# Laboratorio 4 - Procesamiento de Datos COVID-19 con PySpark

## Descripción 


Este laboratorio tiene como objetivo aplicar técnicas de **procesamiento de datos masivos** utilizando **Apache Spark** y **PySpark**, trabajando con datasets de COVID-19 en Colombia. Se realiza el análisis tanto en **Google Colab** como en **AWS EMR / JupyterHub**, incluyendo procesamiento a nivel de **DataFrames** y **SparkSQL**, con almacenamiento de resultados en **CSV** y **Parquet**, tanto en **Google Drive** como en **AWS S3**.

---

## Objetivos

- Leer datasets de COVID-19 desde Google Drive y AWS S3.
- Realizar procesamiento básico de datos con **DataFrames**:
  - Eliminación y creación de columnas.
  - Filtrado de registros por criterios relevantes.
  - Agrupaciones y consultas categóricas.
- Realizar análisis con **SparkSQL**.
- Responder preguntas de negocio sobre casos COVID-19.
- Guardar resultados procesados en formatos **CSV** y **Parquet**, tanto en **Google Drive** como en **S3**.

---

## Datos

Los datasets utilizados se encuentran en la carpeta `datasets/covid19/`:

- `Casos_positivos_de_COVID-19_en_Colombia-1K.csv` (1.000 registros)
- `Casos_positivos_de_COVID-19_en_Colombia-100K.csv` (100.000 registros)

Columnas principales:

- `fecha reporte web`, `ID de caso`, `Nombre departamento`, `Nombre municipio`, `Edad`, `Sexo`, `Tipo de contagio`, `Ubicación del caso`, `Estado`, entre otras.

---

## Estructura del Notebook

El notebook se organizó en bloques o secciones para un flujo lógico de procesamiento:

### 1. Configuración del entorno

- Montaje de Google Drive (en Colab).
- Instalación y configuración de PySpark y FindSpark (solo en Colab).
- Inicialización de `SparkSession`.

### 2. Lectura de datos

- Lectura del CSV desde Google Drive (Colab) o AWS S3 (JupyterHub / EMR).
- Creación de DataFrame `covid`.

### 3. Procesamiento básico de DataFrames

- Eliminación y creación de columnas.
- Filtrado de datos por criterios de interés (departamento, sexo, edad, etc.).
- Agrupación y conteo de casos por categorías.

Ejemplos:

```python
# Filtrar casos por departamento
df_filtrado = covid.filter(covid['Nombre departamento'] == 'Cundinamarca')

# Agrupar por sexo y contar casos
df_sexo = covid.groupBy("Sexo").count()
4. Análisis con SparkSQL
Registro del DataFrame como vista temporal covid.

Consultas SQL equivalentes a los análisis con DataFrame:

python
Copiar código
spark.sql("""
    SELECT `Nombre departamento`, COUNT(*) AS total_casos
    FROM covid
    GROUP BY `Nombre departamento`
    ORDER BY total_casos DESC
    LIMIT 10
""")
5. Preguntas de negocio
Top 10 departamentos con más casos de COVID-19

Top 10 ciudades con más casos de COVID-19

Top 10 días con más casos

Distribución de casos por edades

Pregunta propia: Número de casos por tipo de contagio

Cada pregunta se resolvió con DataFrames y con SparkSQL.

6. Guardado de resultados
Resultados almacenados en CSV y Parquet.

Directorios de salida:

Google Colab: /content/gdrive/MyDrive/out/df_csv y /content/gdrive/MyDrive/out/df_parquet

AWS S3: s3a://yasirblandon-datalake/out/df_csv y s3a://yasirblandon-datalake/out/df_parquet

Ejemplo de guardado:

python
Copiar código
df_departamentos.coalesce(1).write.format("csv").option("header","true").mode("overwrite").save(csv_dir_s3 + "/departamentos")
df_departamentos.write.format("parquet").mode("overwrite").save(parquet_dir_s3 + "/departamentos")
Resultados
Se obtuvieron los 10 departamentos, 10 ciudades y 10 días con más casos de COVID-19.

Se generó la distribución de casos por edades.

Se respondió la pregunta propia sobre casos por tipo de contagio.

Los resultados están disponibles en Google Drive y en el bucket S3, en ambos formatos CSV y Parquet.

Conclusiones
Se evidencia la eficiencia de PySpark para procesar grandes volúmenes de datos.

El análisis permite identificar patrones relevantes en la distribución de casos COVID-19.

La integración de DataFrames y SparkSQL facilita consultas tanto programáticas como declarativas.

Almacenamiento en CSV y Parquet garantiza compatibilidad con otros sistemas y procesos de análisis.