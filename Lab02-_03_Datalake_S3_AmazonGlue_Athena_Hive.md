# README.md – Lab 02 y 03: Procesamiento de Datos en AWS EMR, HDFS, Hive y Spark
**ST0263 – Tópicos Especiales en Telemática**  

**Laboratorio 02 y 03 – Procesamiento de Datos con EMR, HDFS, Hive y Spark**  
**Profesor:** Edwin Nelson Montoya Munera  
**Autor:** Yasir Enrique Blandon Varela  
**GitHub:** [Yblandonv](https://github.com/Yblandonv)

---

## 1. Objetivo del laboratorio

El propósito del **Lab 02-3** es comprender y aplicar un flujo completo de **procesamiento de datos** utilizando **servicios AWS** y herramientas del ecosistema **Hadoop y Spark**. Se cubren dos áreas principales:

- Procesamiento SQL sobre datos almacenados en **HDFS** usando **Hive** y gestionado desde **Hue**.  
- Procesamiento distribuido con **Apache Spark (PySpark)**, con lectura desde HDFS y almacenamiento de resultados en **S3**.

---

## 2. Parte 1 – HDFS, Hive, Hue y EMR

### 2.1. Objetivo
Cargar, consultar y procesar datos alojados en HDFS mediante Hive, gestionando todo desde la interfaz web Hue.

### 2.2. Estructura de Datos en HDFS

Se cargan dos datasets dentro del directorio:

/user/hadoop/datasets/onu/

Cada dataset se aloja en una subcarpeta independiente:

* hdi/hdi-data.csv
* export/export-data.csv

Esto permite crear **tablas externas** en Hive basadas en rutas específicas de HDFS.

### 2.3. Creación de Tablas Externas en Hive
Desde **Hue → Query Editors → Hive**:  

**Tabla export**

```sql
CREATE EXTERNAL TABLE export(
    country STRING,
    export DOUBLE
)
ROW FORMAT DELIMITED
FIELDS TERMINATED BY ','
LOCATION 'hdfs:///user/hadoop/datasets/onu/export/';
```

**Tabla hdi**

```sql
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
```

### 2.4. Consultas Básicas en Hive

```sql
SELECT * FROM export LIMIT 10;
SELECT * FROM hdi LIMIT 10;
```

### 2.5. JOIN entre Tablas

```sql
SELECT h.country, h.hdi, e.export
FROM hdi h
JOIN export e
ON h.country = e.country
LIMIT 20;
```

### 2.6. WordCount en Hive

**Crear tabla destino**

```sql
CREATE TABLE wordcount (
    word STRING,
    count INT
);
```sql

**Procesamiento**

```sql
INSERT OVERWRITE TABLE wordcount
SELECT word, COUNT(1)
FROM (
    SELECT explode(split(line, ' ')) AS word
    FROM docs
) as w
GROUP BY word;
```sql

## 3. Parte 2 – Apache Spark (PySpark) con EMR Notebook / Zeppelin / Jupyter

### 3.1. Objetivo
Ejecutar procesamiento distribuido con PySpark utilizando un Notebook en EMR, consultando datos desde HDFS y guardando resultados en Amazon S3.

### 3.2. Lectura de Datos con PySpark desde HDFS

```python
Copiar código
df = spark.read.csv(
    'hdfs:///user/hadoop/datasets/onu/hdi/',
    inferSchema=True,
    header=True
)
df.show(10)
```

### 3.3. Crear Vista Temporal y Consultar Datos

```python
Copiar código
df.createOrReplaceTempView("hdi")

dfsql = spark.sql("""
    SELECT country, lifeex
    FROM hdi
    WHERE lifeex > 80
""")

dfsql.show()
```

### 3.4. Guardar Resultados en Amazon S3

Verificar que el bucket exista:

```bash
s3://yasir-blandon-datalake/resultados-spark/
```

**Código de escritura**

```python
write_uri = "s3://yasir-blandon-datalake/resultados-spark/df_csv"

dfsql.coalesce(1) \
     .write.format("csv") \
     .option("header", "true") \
     .save(write_uri)
```

Los resultados se guardan como CSV en S3 con los países que tienen esperanza de vida > 80 años.


## 4. Conclusiones del Laboratorio

* Se aprendió a estructurar datos en HDFS y crear tablas externas en Hive.

* Se ejecutaron consultas SQL avanzadas, incluyendo JOIN y funciones explode() para WordCount.

* Se integró PySpark con HDFS para procesamiento distribuido.

* Se guardaron resultados procesados en Amazon S3 usando Spark.

* Se comprobó cómo EMR, Hive, Hue y Spark trabajan juntos para conformar un flujo completo de procesamiento Big Data.