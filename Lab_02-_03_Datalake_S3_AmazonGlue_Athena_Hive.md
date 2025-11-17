📘 Laboratorio 3 – Procesamiento de Datos en AWS EMR, HDFS, Hive y Spark

Este laboratorio tiene como objetivo comprender y aplicar un flujo completo de procesamiento de datos utilizando servicios de AWS y herramientas del ecosistema Hadoop y Spark. El trabajo se divide en dos partes complementarias, que permiten cubrir tanto el procesamiento SQL sobre datos almacenados en HDFS como el procesamiento distribuido con Apache Spark almacenando resultados en S3.

🧩 Parte 1 – HDFS, Hive, Hue y EMR
🎯 Objetivo

Cargar, consultar y procesar datos alojados en HDFS mediante Hive utilizando una instancia de Amazon EMR, gestionando todo desde la interfaz web Hue.

🗂️ 1. Estructura de Datos en HDFS

Se cargan dos datasets dentro del directorio:

/user/hadoop/datasets/onu/


Cada dataset se aloja en una subcarpeta independiente:

hdi/hdi-data.csv

export/export-data.csv

Esto permite crear tablas externas en Hive basadas en rutas específicas de HDFS.

📊 2. Creación de Tablas Externas en Hive

Desde Hue → Query Editors → Hive:

Tabla export
CREATE EXTERNAL TABLE export(
    country STRING,
    export DOUBLE
)
ROW FORMAT DELIMITED
FIELDS TERMINATED BY ','
LOCATION 'hdfs:///user/hadoop/datasets/onu/export/';

Tabla hdi
CREATE EXTERNAL TABLE hdi(
    id BIGINT,
    country STRING,
    hdi DOUBLE,
    lifeex DOUBLE,
    myschool DOUBLE,
    eyschool DOUBLE,
    gni BIGINT,
    gni2 BIGINT,
    nihdi DOUBLE
)
ROW FORMAT DELIMITED
FIELDS TERMINATED BY ','
LOCATION 'hdfs:///user/hadoop/datasets/onu/hdi/';

🔍 3. Consultas Básicas en Hive
SELECT * FROM export LIMIT 10;
SELECT * FROM hdi LIMIT 10;

🔗 4. JOIN entre Tablas
SELECT h.country, h.hdi, e.export
FROM hdi h
JOIN export e
ON h.country = e.country
LIMIT 20;

📝 5. WordCount en Hive
Crear tabla destino:
CREATE TABLE wordcount (
    word STRING,
    count INT
);

Procesamiento:
INSERT OVERWRITE TABLE wordcount
SELECT word, COUNT(1)
FROM (
    SELECT explode(split(line, ' ')) AS word
    FROM docs
) as w
GROUP BY word;

🚀 Parte 2 – Apache Spark (PySpark) con EMR Notebook / Zeppelin / Jupyter
🎯 Objetivo

Ejecutar procesamiento distribuido con PySpark utilizando un JupyterHub o Zeppelin Notebook en EMR, consultando datos desde HDFS y guardando resultados en Amazon S3.

🗂️ 1. Lectura de Datos con PySpark desde HDFS
df = spark.read.csv(
    'hdfs:///user/hadoop/datasets/onu/hdi/',
    inferSchema=True,
    header=True
)
df.show(10)

📑 2. Crear Vista Temporal y Consultar Datos
df.createOrReplaceTempView("hdi")

dfsql = spark.sql("""
    SELECT country, lifeex
    FROM hdi
    WHERE lifeex > 80
""")

dfsql.show()

☁️ 3. Guardar Resultados en Amazon S3

Antes de ejecutar, verificar que el bucket exista:

s3://yasir-blandon-datalake/resultados-spark/

Código de escritura:
write_uri = "s3://yasir-blandon-datalake/resultados-spark/df_csv"

dfsql.coalesce(1) \
     .write.format("csv") \
     .option("header", "true") \
     .save(write_uri)


Esto genera un archivo CSV en S3 con los países que tienen una esperanza de vida mayor a 80 años.

📦 4. Verificación en S3

Los resultados deben aparecer dentro de:

yasir-blandon-datalake/
    resultados-spark/
        df_csv/
            part-0000....csv
            _SUCCESS

🧠 Conclusiones del Laboratorio

Se aprendió a estructurar datos en HDFS y crear tablas externas en Hive.

Se ejecutaron consultas SQL avanzadas, incluyendo JOIN y funciones como explode() para WordCount.

Se integró PySpark con HDFS para procesamiento distribuido real.

Se guardaron resultados procesados en S3 usando el driver de Spark.

Se comprobó cómo EMR, Hive, Hue y Spark trabajan juntos para conformar un flujo de procesamiento Big Data completo.