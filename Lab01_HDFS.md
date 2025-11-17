# README.md – Lab 01: HDFS

**ST0263 – Tópicos Especiales en Telemática**

**Laboratorio 01 – Manejo de archivos con HDFS**  
**Profesor:** Edwin Nelson Montoya Munera  
**Autor:** Yasir Enrique Blandon Varela  
**GitHub:** [Yblandonv](https://github.com/Yblandonv)

## 1. Objetivo del laboratorio

El propósito del Lab 01 es aprender a interactuar con el sistema de archivos distribuido de Hadoop (HDFS) para almacenar, consultar y administrar datos de manera eficiente en un entorno de Big Data.

En este laboratorio se aprenden y validan los siguientes conceptos:

- Subida y descarga de archivos desde HDFS usando la terminal SSH.
- Exploración de archivos y directorios en HDFS (`ls`, `cat`, `head`).
- Acceso y visualización de archivos mediante la interfaz web Hue.
- Validación de persistencia de datos dentro del cluster y recomendaciones para almacenamiento seguro en S3.
- Comprensión de cómo los clusters EMR gestionan los datos y la importancia de guardar información fuera del cluster para evitar pérdidas.

## 2. Configuración del cluster EMR

El cluster se creó siguiendo la guía oficial proporcionada por el profesor y usando la versión previamente configurada de EMR.

**Versión del cluster:** 
 
EMR Release: 7.10.0

**Aplicaciones instaladas:**  
- Hadoop  
- Spark  
- Hue 4.11.0  
- JupyterHub 1.5.0  
- Livy  
- Zeppelin  
- Tez  
- HCatalog  
- Hype

**Bootstrap Action:**  

No fue necesario instalar librerías adicionales para este laboratorio, dado que el foco principal fue HDFS y Hue.

**Configuración adicional:**  

- Persistencia de archivos mediante bucket S3 para evitar pérdida de datos al finalizar el cluster.  
- Configuración de claves SSH para acceso seguro al nodo master.  
- Ajustes de seguridad y puertos habilitados para Hue y HDFS.

## 3. Reglas de seguridad (Security Groups)

Se verificaron y mantuvieron las reglas necesarias para el acceso a las interfaces del cluster:

| Servicio | Puerto | Tipo | Origen |
|----------|-------|------|--------|
| SSH      | 22    | TCP personalizado | 0.0.0.0/0 |
| Hue      | 8888  | TCP personalizado | 0.0.0.0/0 |

Estas reglas permiten acceder correctamente a:

- Hue
- Nodos de Hadoop
- Spark UI

## 4. Procedimiento y validación

1. Creación del directorio local y descarga de archivos desde HDFS:

```bash
mkdir -p ~/mis_datasets
hdfs dfs -get /user/hadoop/datasets/gutenberg-small/*.txt ~/mis_datasets/
ls -l ~/mis_datasets
```

Subida de archivos a HDFS (opcional si se trabajaba localmente primero):

```bash
hdfs dfs -put ~/mis_datasets/*.txt /user/hadoop/datasets/
```

Verificación de archivos en HDFS:

```bash
hdfs dfs -ls /user/hadoop/datasets/
hdfs dfs -cat /user/hadoop/datasets/<archivo>.txt | head
```

Acceso a Hue y visualización de archivos en HDFS a través de:

```bash
http://ec2-54-166-160-61.compute-1.amazonaws.com:8888/
```

Se confirmó que todos los archivos se visualizaron correctamente y que el sistema de archivos estaba operativo.


## 5. Conclusiones

Se logró subir, consultar y visualizar archivos en HDFS utilizando tanto la terminal SSH como la interfaz Hue.

Se comprendió la importancia de almacenar datos de manera persistente en S3 para prevenir pérdida de información cuando un cluster EMR termina.

Hue permitió una exploración gráfica intuitiva de los datos, complementando la gestión vía terminal.

El laboratorio proporcionó la base necesaria para los siguientes ejercicios de procesamiento y análisis de datos en Big Data.

## Laboratorio completado

El cluster funcionó correctamente, y todos los archivos fueron gestionados de manera segura dentro del entorno HDFS y Hue.
