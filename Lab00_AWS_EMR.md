# 📄 README.md – Lab 00: Configuración de AWS EMR
**ST0263 – Tópicos Especiales en Telemática**

**Laboratorio 00 – Configuración de Ambiente AWS EMR para Big Data**  
**Profesor:** Edwin Nelson Montoya Munera  
**Autor:** Yasir Enrique Blandon Varela  
**GitHub:** [Yblandonv](https://github.com/Yblandonv)

---

## 🎯 1. Objetivo del laboratorio

El propósito del **Lab 00** es crear y configurar un entorno funcional de Big Data utilizando **Amazon EMR**, que servirá como base para los laboratorios posteriores del curso ST0263.

En este laboratorio se aprenden y validan los siguientes conceptos:

- Creación de un clúster EMR en AWS Academy.
- Configuración de servicios clave: **Hadoop, Spark, Hue, Zeppelin y JupyterHub**.
- Configuración de reglas de seguridad y puertos del nodo master.
- Instalación automática de librerías Python mediante una *bootstrap action*.
- Pruebas iniciales de Spark, Python, pandas, sklearn y matplotlib desde JupyterHub.
- Validación del acceso a las interfaces web del clúster.

---

## 🏗️ 2. Configuración del clúster EMR

El clúster se creó siguiendo la guía oficial entregada por el profesor y el documento:

**Install-AWS-EMR-7.10.0.pdf**

### ✔ Versión del clúster
- EMR Release: 7.10.0

### ✔ Aplicaciones instaladas
- Hadoop
- Spark
- Hue 4.11.0
- JupyterHub 1.5.0
- Livy
- Zeppelin
- Tez
- HCatalog
- Hype

### ✔ Bootstrap Action
Se usó el script:

s3://st0263-yasir-emr/install-my-jupyter-libraries.sh

yaml
Copiar código

Este script instaló las librerías:

- boto3
- nltk
- scipy
- scikit-learn
- pandas

### ✔ Configuración adicional
- Bucket S3 usado para persistencia de JupyterHub y logs del clúster.
- Configuración de claves SSH con el par de claves `vockey`.
- Ajustes de seguridad en el nodo master.

---

## 🔐 3. Reglas de seguridad (Security Groups)

Se agregaron reglas para permitir acceso a las aplicaciones del clúster desde el navegador:

| Servicio | Puerto | Tipo | Origen |
|----------|--------|------|--------|
| SSH | 22 | TCP personalizado | 0.0.0.0/0 (como en la guía del profesor) |
| Hue | 8888 | TCP personalizado | 0.0.0.0/0 |
| JupyterHub | 9443 | TCP personalizado | 0.0.0.0/0 |
| Zeppelin | 8890 | TCP personalizado | 0.0.0.0/0 |
| Spark History Server | 18080 | TCP personalizado | 0.0.0.0/0 |

Estas reglas permiten acceder correctamente a:

- Hue
- JupyterHub
- Zeppelin
- Nodos de Hadoop
- Spark UI

---

## 🌐 4. Validación de interfaces del clúster

Se verificó el acceso a los siguientes servicios:

- **Hue**: `http://<IP-MASTER>:8888/`
- **JupyterHub**: `https://<IP-MASTER>:9443/`
- **Zeppelin**: `http://<IP-MASTER>:8890/`
- **Spark History Server**: `http://<IP-MASTER>:18080/`

Todos los servicios funcionaron correctamente.

---

## 📘 5. Ejecución de pruebas en JupyterHub

Una vez instalado el entorno y las librerías, se realizaron pruebas dentro de un Notebook `.ipynb` usando PySpark y Python.

### ✔ Inicialización del contexto Spark
```python
spark
sc
Resultados esperados:

php-template
Copiar código
<pyspark.sql.session.SparkSession ...>
<SparkContext master=yarn appName=pyspark-shell>
✔ Prueba con pandas
python
Copiar código
import pandas as pd
df = pd.DataFrame({...})
print(df)
✔ Prueba con matplotlib
Generación de un gráfico sencillo.

✔ Prueba con scikit-learn
python
Copiar código
from sklearn import datasets
iris = datasets.load_iris()
digits = datasets.load_digits()
Salidas correctas.

📝 6. Archivos incluidos en esta carpeta
mathematica
Copiar código
lab00-aws-emr/
│
├── lab00-emr.ipynb       ← Notebook ejecutado con todas las pruebas
├── pruebas.ipynb         ← (opcional) notebook adicional de verificación
├── evidencias/
│     ├── hue.png
│     ├── jupyterhub.png
│     ├── zeppelin.png
│     └── spark-ui.png
└── README.md             ← Este archivo
📝 7. Conclusiones
Se creó exitosamente un clúster EMR funcional en AWS Academy.

Todas las herramientas necesarias para los laboratorios de Big Data fueron instaladas y probadas.

El acceso a Hue, JupyterHub y Zeppelin se validó sin problemas.

El ambiente quedó listo para iniciar el Laboratorio 01 – HDFS.

Las evidencias fueron guardadas en un repositorio GitHub como lo solicita el curso.

✔ Laboratorio completado
El clúster funciona correctamente y el entorno está completamente configurado para continuar con los siguientes laboratorios.