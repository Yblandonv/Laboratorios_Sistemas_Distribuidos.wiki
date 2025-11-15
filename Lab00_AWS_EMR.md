<html>
<body>
<!--StartFragment--><h1 data-start="222" data-end="275">📄 <strong data-start="227" data-end="275">README.md – Lab 00: Configuración de AWS EMR</strong></h1>
<h3 data-start="277" data-end="328"><strong data-start="281" data-end="326">ST0263 – Tópicos Especiales en Telemática</strong></h3>
<p data-start="329" data-end="543"><strong data-start="329" data-end="397">Laboratorio 00 – Configuración de Ambiente AWS EMR para Big Data</strong><br data-start="397" data-end="400">
<strong data-start="400" data-end="413">Profesor:</strong> Edwin Nelson Montoya Munera<br data-start="441" data-end="444">
<strong data-start="444" data-end="454">Autor:</strong> <strong data-start="455" data-end="487">Yasir Enrique Blandon Varela</strong><br data-start="487" data-end="490">
<strong data-start="490" data-end="501">GitHub:</strong> <a data-start="502" data-end="543" class="decorated-link" rel="noopener" target="_new" href="https://github.com/Yblandonv">Yblandonv<span aria-hidden="true" class="ms-0.5 inline-block align-middle leading-none"><svg width="20" height="20" viewBox="0 0 20 20" fill="currentColor" xmlns="http://www.w3.org/2000/svg" data-rtl-flip="" class="block h-[0.75em] w-[0.75em] stroke-current stroke-[0.75]"><path d="M14.3349 13.3301V6.60645L5.47065 15.4707C5.21095 15.7304 4.78895 15.7304 4.52925 15.4707C4.26955 15.211 4.26955 14.789 4.52925 14.5293L13.3935 5.66504H6.66011C6.29284 5.66504 5.99507 5.36727 5.99507 5C5.99507 4.63273 6.29284 4.33496 6.66011 4.33496H14.9999L15.1337 4.34863C15.4369 4.41057 15.665 4.67857 15.665 5V13.3301C15.6649 13.6973 15.3672 13.9951 14.9999 13.9951C14.6327 13.9951 14.335 13.6973 14.3349 13.3301Z"></path></svg></span></a></p>
<hr data-start="545" data-end="548">
<h1 data-start="550" data-end="586">🎯 <strong data-start="555" data-end="586">1. Objetivo del laboratorio</strong></h1>
<p data-start="588" data-end="771">El propósito del <strong data-start="605" data-end="615">Lab 00</strong> es crear y configurar un entorno funcional de Big Data utilizando <strong data-start="682" data-end="696">Amazon EMR</strong>, que servirá como base para los laboratorios posteriores del curso ST0263.</p>
<p data-start="773" data-end="840">En este laboratorio se aprenden y validan los siguientes conceptos:</p>
<ul data-start="842" data-end="1268">
<li data-start="842" data-end="888">
<p data-start="844" data-end="888">Creación de un clúster EMR en AWS Academy.</p>
</li>
<li data-start="889" data-end="973">
<p data-start="891" data-end="973">Configuración de servicios clave: <strong data-start="925" data-end="970">Hadoop, Spark, Hue, Zeppelin y JupyterHub</strong>.</p>
</li>
<li data-start="974" data-end="1041">
<p data-start="976" data-end="1041">Configuración de reglas de seguridad y puertos del nodo master.</p>
</li>
<li data-start="1042" data-end="1121">
<p data-start="1044" data-end="1121">Instalación automática de librerías Python mediante una <em data-start="1100" data-end="1118">bootstrap action</em>.</p>
</li>
<li data-start="1122" data-end="1208">
<p data-start="1124" data-end="1208">Pruebas iniciales de Spark, Python, pandas, sklearn y matplotlib desde JupyterHub.</p>
</li>
<li data-start="1209" data-end="1268">
<p data-start="1211" data-end="1268">Validación del acceso a las interfaces web del clúster.</p>
</li>
</ul>
<hr data-start="1270" data-end="1273">
<h1 data-start="1275" data-end="1317">🏗️ <strong data-start="1281" data-end="1317">2. Configuración del clúster EMR</strong></h1>
<p data-start="1319" data-end="1405">El clúster se creó siguiendo la guía oficial entregada por el profesor y el documento:</p>
<p data-start="1407" data-end="1437"><strong data-start="1407" data-end="1437">Install-AWS-EMR-7.10.0.pdf</strong></p>
<h3 data-start="1439" data-end="1468">✔ <strong data-start="1445" data-end="1468">Versión del clúster</strong></h3>
<ul data-start="1469" data-end="1496">
<li data-start="1469" data-end="1496">
<p data-start="1471" data-end="1496"><strong data-start="1471" data-end="1487">EMR Release:</strong> 7.10.0</p>
</li>
</ul>
<h3 data-start="1498" data-end="1531">✔ <strong data-start="1504" data-end="1531">Aplicaciones instaladas</strong></h3>
<ul data-start="1532" data-end="1640">
<li data-start="1532" data-end="1542">
<p data-start="1534" data-end="1542">Hadoop</p>
</li>
<li data-start="1543" data-end="1552">
<p data-start="1545" data-end="1552">Spark</p>
</li>
<li data-start="1553" data-end="1567">
<p data-start="1555" data-end="1567">Hue 4.11.0</p>
</li>
<li data-start="1568" data-end="1588">
<p data-start="1570" data-end="1588">JupyterHub 1.5.0</p>
</li>
<li data-start="1589" data-end="1597">
<p data-start="1591" data-end="1597">Livy</p>
</li>
<li data-start="1598" data-end="1610">
<p data-start="1600" data-end="1610">Zeppelin</p>
</li>
<li data-start="1611" data-end="1618">
<p data-start="1613" data-end="1618">Tez</p>
</li>
<li data-start="1619" data-end="1631">
<p data-start="1621" data-end="1631">HCatalog</p>
</li>
<li data-start="1632" data-end="1640">
<p data-start="1634" data-end="1640">Hype</p>
</li>
</ul>
<h3 data-start="1642" data-end="1668">✔ <strong data-start="1648" data-end="1668">Bootstrap Action</strong></h3>
<p data-start="1669" data-end="1686">Se usó el script:</p>
<pre class="overflow-visible!" data-start="1688" data-end="1749"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span>s3://st0263-yasir-emr/install-my-jupyter-libraries.sh
</span></span></code></div></div></pre>
<p data-start="1751" data-end="1785">Este script instaló las librerías:</p>
<ul data-start="1787" data-end="1843">
<li data-start="1787" data-end="1796">
<p data-start="1789" data-end="1796">boto3</p>
</li>
<li data-start="1797" data-end="1805">
<p data-start="1799" data-end="1805">nltk</p>
</li>
<li data-start="1806" data-end="1815">
<p data-start="1808" data-end="1815">scipy</p>
</li>
<li data-start="1816" data-end="1832">
<p data-start="1818" data-end="1832">scikit-learn</p>
</li>
<li data-start="1833" data-end="1843">
<p data-start="1835" data-end="1843">pandas</p>
</li>
</ul>
<h3 data-start="1845" data-end="1878">✔ <strong data-start="1851" data-end="1878">Configuración adicional</strong></h3>
<ul data-start="1879" data-end="2055">
<li data-start="1879" data-end="1950">
<p data-start="1881" data-end="1950">Bucket S3 usado para persistencia de JupyterHub y logs del clúster.</p>
</li>
<li data-start="1951" data-end="2013">
<p data-start="1953" data-end="2013">Configuración de claves SSH con el par de claves <code data-start="2002" data-end="2010">vockey</code>.</p>
</li>
<li data-start="2014" data-end="2055">
<p data-start="2016" data-end="2055">Ajustes de seguridad en el nodo master.</p>
</li>
</ul>
<hr data-start="2057" data-end="2060">
<h1 data-start="2062" data-end="2111">🔐 <strong data-start="2067" data-end="2111">3. Reglas de seguridad (Security Groups)</strong></h1>
<p data-start="2113" data-end="2204">Se agregaron reglas para permitir acceso a las aplicaciones del clúster desde el navegador:</p>
<div class="_tableContainer_1rjym_1"><div tabindex="-1" class="group _tableWrapper_1rjym_13 flex w-fit flex-col-reverse">
Servicio | Puerto | Tipo | Origen
-- | -- | -- | --
SSH | 22 | TCP personalizado | 0.0.0.0/0 (como en la guía del profesor)
Hue | 8888 | TCP personalizado | 0.0.0.0/0
JupyterHub | 9443 | TCP personalizado | 0.0.0.0/0
Zeppelin | 8890 | TCP personalizado | 0.0.0.0/0
Spark History Server | 18080 | TCP personalizado | 0.0.0.0/0

</div></div>
<p data-start="2597" data-end="2643">Estas reglas permiten acceder correctamente a:</p>
<ul data-start="2645" data-end="2713">
<li data-start="2645" data-end="2652">
<p data-start="2647" data-end="2652">Hue</p>
</li>
<li data-start="2653" data-end="2667">
<p data-start="2655" data-end="2667">JupyterHub</p>
</li>
<li data-start="2668" data-end="2680">
<p data-start="2670" data-end="2680">Zeppelin</p>
</li>
<li data-start="2681" data-end="2700">
<p data-start="2683" data-end="2700">Nodos de Hadoop</p>
</li>
<li data-start="2701" data-end="2713">
<p data-start="2703" data-end="2713">Spark UI</p>
</li>
</ul>
<hr data-start="2715" data-end="2718">
<h1 data-start="2720" data-end="2768">🌐 <strong data-start="2725" data-end="2768">4. Validación de interfaces del clúster</strong></h1>
<p data-start="2770" data-end="2819">Se verificó el acceso a los siguientes servicios:</p>
<h3 data-start="2821" data-end="2836">✔ <strong data-start="2827" data-end="2834">Hue</strong></h3>
<p data-start="2837" data-end="2887">Acceso a través de:<br data-start="2856" data-end="2859">
<code data-start="2859" data-end="2885">http://&lt;IP-MASTER&gt;:8888/</code></p>
<h3 data-start="2889" data-end="2911">✔ <strong data-start="2895" data-end="2909">JupyterHub</strong></h3>
<p data-start="2912" data-end="2963">Acceso a través de:<br data-start="2931" data-end="2934">
<code data-start="2934" data-end="2961">https://&lt;IP-MASTER&gt;:9443/</code></p>
<h3 data-start="2965" data-end="2985">✔ <strong data-start="2971" data-end="2983">Zeppelin</strong></h3>
<p data-start="2986" data-end="3014"><code data-start="2986" data-end="3012">http://&lt;IP-MASTER&gt;:8890/</code></p>
<h3 data-start="3016" data-end="3048">✔ <strong data-start="3022" data-end="3046">Spark History Server</strong></h3>
<p data-start="3049" data-end="3076"><code data-start="3049" data-end="3076">http://&lt;IP-MASTER&gt;:18080/</code></p>
<p data-start="3078" data-end="3124">Todos los servicios funcionaron correctamente.</p>
<hr data-start="3126" data-end="3129">
<h1 data-start="3131" data-end="3177">📘 <strong data-start="3136" data-end="3177">5. Ejecución de pruebas en JupyterHub</strong></h1>
<p data-start="3179" data-end="3302">Una vez instalado el entorno y las librerías, se realizaron pruebas dentro de un Notebook <code data-start="3269" data-end="3277">.ipynb</code> usando PySpark y Python.</p>
<h3 data-start="3304" data-end="3347">✔ <strong data-start="3310" data-end="3347">Inicialización del contexto Spark</strong></h3>
<pre class="overflow-visible!" data-start="3348" data-end="3370"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-python"><span><span>spark
sc
</span></span></code></div></div></pre>
<p data-start="3372" data-end="3403">Resultados esperados obtenidos:</p>
<pre class="overflow-visible!" data-start="3405" data-end="3500"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span><span class="language-xml"><span class="hljs-tag">&lt;<span class="hljs-name">pyspark.sql.session.SparkSession</span></span></span></span><span> </span><span><span class="hljs-attr">...</span></span><span>&gt;
</span><span><span class="hljs-tag">&lt;<span class="hljs-name">SparkContext</span></span></span><span> </span><span><span class="hljs-attr">master</span></span><span>=</span><span><span class="hljs-string">yarn</span></span><span> </span><span><span class="hljs-attr">appName</span></span><span>=</span><span><span class="hljs-string">pyspark-shell</span></span><span>&gt;
</span></span></code></div></div></pre>
<h3 data-start="3502" data-end="3529">✔ <strong data-start="3508" data-end="3529">Prueba con pandas</strong></h3>
<pre class="overflow-visible!" data-start="3530" data-end="3598"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-python"><span><span><span class="hljs-keyword">import</span></span><span> pandas </span><span><span class="hljs-keyword">as</span></span><span> pd
df = pd.DataFrame({...})
</span><span><span class="hljs-built_in">print</span></span><span>(df)
</span></span></code></div></div></pre>
<h3 data-start="3600" data-end="3631">✔ <strong data-start="3606" data-end="3631">Prueba con matplotlib</strong></h3>
<p data-start="3632" data-end="3666">Generación de un gráfico sencillo.</p>
<h3 data-start="3668" data-end="3701">✔ <strong data-start="3674" data-end="3701">Prueba con scikit-learn</strong></h3>
<p data-start="3702" data-end="3731">Carga de datasets de ejemplo:</p>
<pre class="overflow-visible!" data-start="3733" data-end="3835"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-python"><span><span><span class="hljs-keyword">from</span></span><span> sklearn </span><span><span class="hljs-keyword">import</span></span><span> datasets
iris = datasets.load_iris()
digits = datasets.load_digits()
</span></span></code></div></div></pre>
<p data-start="3837" data-end="3855">Salidas correctas.</p>
<hr data-start="3857" data-end="3860">
<h1 data-start="3862" data-end="3908">📁 <strong data-start="3867" data-end="3908">6. Archivos incluidos en esta carpeta</strong></h1>
<pre class="overflow-visible!" data-start="3910" data-end="4212"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span><span class="hljs-variable">lab00</span></span><span><span class="hljs-operator">-</span></span><span><span class="hljs-variable">aws</span></span><span><span class="hljs-operator">-</span></span><span><span class="hljs-variable">emr</span></span><span><span class="hljs-operator">/</span></span><span>
│
├── </span><span><span class="hljs-variable">lab00</span></span><span><span class="hljs-operator">-</span></span><span><span class="hljs-variable">emr</span></span><span><span class="hljs-operator">.</span></span><span><span class="hljs-variable">ipynb</span></span><span>   ← </span><span><span class="hljs-built_in">Notebook</span></span><span> </span><span><span class="hljs-variable">ejecutado</span></span><span> </span><span><span class="hljs-variable">con</span></span><span> </span><span><span class="hljs-variable">todas</span></span><span> </span><span><span class="hljs-variable">las</span></span><span> </span><span><span class="hljs-variable">pruebas</span></span><span>
├── </span><span><span class="hljs-variable">pruebas</span></span><span><span class="hljs-operator">.</span></span><span><span class="hljs-variable">ipynb</span></span><span>     ← </span><span><span class="hljs-punctuation">(</span></span><span><span class="hljs-variable">opcional</span></span><span><span class="hljs-punctuation">)</span></span><span> </span><span><span class="hljs-variable">notebook</span></span><span> </span><span><span class="hljs-variable">adicional</span></span><span> </span><span><span class="hljs-variable">de</span></span><span> </span><span><span class="hljs-variable">verificaci</span></span><span>ó</span><span><span class="hljs-variable">n</span></span><span>
├── </span><span><span class="hljs-variable">evidencias</span></span><span><span class="hljs-operator">/</span></span><span>
│     ├── </span><span><span class="hljs-variable">hue</span></span><span><span class="hljs-operator">.</span></span><span><span class="hljs-variable">png</span></span><span>
│     ├── </span><span><span class="hljs-variable">jupyterhub</span></span><span><span class="hljs-operator">.</span></span><span><span class="hljs-variable">png</span></span><span>
│     ├── </span><span><span class="hljs-variable">zeppelin</span></span><span><span class="hljs-operator">.</span></span><span><span class="hljs-variable">png</span></span><span>
│     └── </span><span><span class="hljs-variable">spark</span></span><span><span class="hljs-operator">-</span></span><span><span class="hljs-variable">ui</span></span><span><span class="hljs-operator">.</span></span><span><span class="hljs-variable">png</span></span><span>
└── </span><span><span class="hljs-variable">README</span></span><span><span class="hljs-operator">.</span></span><span><span class="hljs-variable">md</span></span><span>          ← </span><span><span class="hljs-variable">Este</span></span><span> </span><span><span class="hljs-variable">archivo</span></span><span>
</span></span></code></div></div></pre>
<hr data-start="4214" data-end="4217">
<h1 data-start="4219" data-end="4243">📝 <strong data-start="4224" data-end="4243">7. Conclusiones</strong></h1>
<ul data-start="4245" data-end="4637">
<li data-start="4245" data-end="4310">
<p data-start="4247" data-end="4310">Se creó exitosamente un clúster EMR funcional en AWS Academy.</p>
</li>
<li data-start="4311" data-end="4412">
<p data-start="4313" data-end="4412">Todas las herramientas necesarias para los laboratorios de Big Data fueron instaladas y probadas.</p>
</li>
<li data-start="4413" data-end="4480">
<p data-start="4415" data-end="4480">El acceso a Hue, JupyterHub y Zeppelin se validó sin problemas.</p>
</li>
<li data-start="4481" data-end="4551">
<p data-start="4483" data-end="4551">El ambiente quedó listo para iniciar el <strong data-start="4523" data-end="4548">Laboratorio 01 – HDFS</strong>.</p>
</li>
<li data-start="4552" data-end="4637">
<p data-start="4554" data-end="4637">Las evidencias fueron guardadas en un repositorio GitHub como lo solicita el curso.</p>
</li>
</ul>
<hr data-start="4639" data-end="4642">
<h1 data-start="4644" data-end="4674">✔ <strong data-start="4648" data-end="4674">Laboratorio completado</strong></h1>
<p data-start="4676" data-end="4801">El clúster funciona correctamente y el entorno está completamente configurado para continuar con los siguientes laboratorios.</p><!--EndFragment-->
</body>
</html>📄 README.md – Lab 00: Configuración de AWS EMR
ST0263 – Tópicos Especiales en Telemática

Laboratorio 00 – Configuración de Ambiente AWS EMR para Big Data
Profesor: Edwin Nelson Montoya Munera
Autor: Yasir Enrique Blandon Varela
GitHub: [Yblandonv](https://github.com/Yblandonv)

🎯 1. Objetivo del laboratorio

El propósito del Lab 00 es crear y configurar un entorno funcional de Big Data utilizando Amazon EMR, que servirá como base para los laboratorios posteriores del curso ST0263.

En este laboratorio se aprenden y validan los siguientes conceptos:

Creación de un clúster EMR en AWS Academy.

Configuración de servicios clave: Hadoop, Spark, Hue, Zeppelin y JupyterHub.

Configuración de reglas de seguridad y puertos del nodo master.

Instalación automática de librerías Python mediante una bootstrap action.

Pruebas iniciales de Spark, Python, pandas, sklearn y matplotlib desde JupyterHub.

Validación del acceso a las interfaces web del clúster.

🏗️ 2. Configuración del clúster EMR

El clúster se creó siguiendo la guía oficial entregada por el profesor y el documento:

Install-AWS-EMR-7.10.0.pdf

✔ Versión del clúster

EMR Release: 7.10.0

✔ Aplicaciones instaladas

Hadoop

Spark

Hue 4.11.0

JupyterHub 1.5.0

Livy

Zeppelin

Tez

HCatalog

Hype

✔ Bootstrap Action

Se usó el script:

s3://st0263-yasir-emr/install-my-jupyter-libraries.sh


Este script instaló las librerías:

boto3

nltk

scipy

scikit-learn

pandas

✔ Configuración adicional

Bucket S3 usado para persistencia de JupyterHub y logs del clúster.

Configuración de claves SSH con el par de claves vockey.

Ajustes de seguridad en el nodo master.

🔐 3. Reglas de seguridad (Security Groups)

Se agregaron reglas para permitir acceso a las aplicaciones del clúster desde el navegador:

Servicio	Puerto	Tipo	Origen
SSH	22	TCP personalizado	0.0.0.0/0 (como en la guía del profesor)
Hue	8888	TCP personalizado	0.0.0.0/0
JupyterHub	9443	TCP personalizado	0.0.0.0/0
Zeppelin	8890	TCP personalizado	0.0.0.0/0
Spark History Server	18080	TCP personalizado	0.0.0.0/0

Estas reglas permiten acceder correctamente a:

Hue

JupyterHub

Zeppelin

Nodos de Hadoop

Spark UI

🌐 4. Validación de interfaces del clúster

Se verificó el acceso a los siguientes servicios:

✔ Hue

Acceso a través de:
http://<IP-MASTER>:8888/

✔ JupyterHub

Acceso a través de:
https://<IP-MASTER>:9443/

✔ Zeppelin

http://<IP-MASTER>:8890/

✔ Spark History Server

http://<IP-MASTER>:18080/

Todos los servicios funcionaron correctamente.

📘 5. Ejecución de pruebas en JupyterHub

Una vez instalado el entorno y las librerías, se realizaron pruebas dentro de un Notebook .ipynb usando PySpark y Python.

✔ Inicialización del contexto Spark
spark
sc


Resultados esperados obtenidos:

<pyspark.sql.session.SparkSession ...>
<SparkContext master=yarn appName=pyspark-shell>

✔ Prueba con pandas
import pandas as pd
df = pd.DataFrame({...})
print(df)

✔ Prueba con matplotlib

Generación de un gráfico sencillo.

✔ Prueba con scikit-learn

Carga de datasets de ejemplo:

from sklearn import datasets
iris = datasets.load_iris()
digits = datasets.load_digits()


Salidas correctas.

📁 6. Archivos incluidos en esta carpeta
lab00-aws-emr/
│
├── lab00-emr.ipynb   ← Notebook ejecutado con todas las pruebas
├── pruebas.ipynb     ← (opcional) notebook adicional de verificación
├── evidencias/
│     ├── hue.png
│     ├── jupyterhub.png
│     ├── zeppelin.png
│     └── spark-ui.png
└── README.md          ← Este archivo

📝 7. Conclusiones

Se creó exitosamente un clúster EMR funcional en AWS Academy.

Todas las herramientas necesarias para los laboratorios de Big Data fueron instaladas y probadas.

El acceso a Hue, JupyterHub y Zeppelin se validó sin problemas.

El ambiente quedó listo para iniciar el Laboratorio 01 – HDFS.

Las evidencias fueron guardadas en un repositorio GitHub como lo solicita el curso.

✔ Laboratorio completado

El clúster funciona correctamente y el entorno está completamente configurado para continuar con los siguientes laboratorios.