# Trabajo académico final escrito: Análisis de datos del Campeonato Mundial de Fórmula 1
**Autores**
- Marcelo Jaime Quispe Ccachuco
- Víctor Hugo Chirinos Barrios
## 1. Introducción

La Fórmula 1 es la máxima categoría del automovilismo mundial y genera una gran cantidad de información relacionada con pilotos, escuderías, circuitos, carreras y resultados históricos. El análisis de estos datos permite identificar patrones de comportamiento y desarrollar modelos predictivos que contribuyan a la toma de decisiones basada en datos.

El presente proyecto tiene como objetivo desarrollar un sistema de análisis y predicción utilizando información histórica del campeonato mundial de Fórmula 1. Para ello, se empleó un dataset obtenido de Kaggle, el cual fue almacenado en una base de datos SQLite para facilitar su consulta y procesamiento. Posteriormente, se realizaron tareas de análisis exploratorio, visualización de datos y modelado predictivo mediante herramientas de ciencia de datos en Python.

## 2. Marco teórico de las tecnologías y librerías utilizadas

### 2.1 Python

Python es un lenguaje de programación de alto nivel ampliamente utilizado en ciencia de datos, inteligencia artificial y aprendizaje automático. Su sintaxis sencilla y la disponibilidad de numerosas librerías especializadas permiten desarrollar aplicaciones orientadas al análisis y procesamiento de grandes volúmenes de datos.

En este proyecto, Python fue utilizado para realizar las tareas de extracción, transformación y carga de datos (ETL), análisis exploratorio, generación de visualizaciones y desarrollo del modelo predictivo.

### 2.2 Jupyter Lab

Jupyter Lab es un entorno de desarrollo interactivo que facilita la creación y ejecución de documentos que combinan código, texto, gráficos y resultados. Esta herramienta permite documentar cada etapa del análisis de datos dentro de un mismo entorno de trabajo.

Durante el desarrollo del proyecto se utilizó Jupyter Lab para implementar y documentar todos los procesos relacionados con el tratamiento de datos y la construcción del modelo predictivo.

### 2.3 SQLite

SQLite es un sistema de gestión de bases de datos relacional ligero y de código abierto que almacena toda la información en un único archivo.

Su principal ventaja es la facilidad de implementación y administración, lo que lo convierte en una solución adecuada para proyectos de análisis de datos y prototipos de Machine Learning.

En este trabajo se utilizó SQLite para almacenar la información proveniente de los archivos CSV y permitir consultas mediante lenguaje SQL.

### 2.4 SQL

SQL (Structured Query Language) es un lenguaje estándar utilizado para administrar y consultar bases de datos relacionales.

Mediante SQL fue posible acceder a la información almacenada en SQLite, realizar consultas, filtrar registros y obtener información relevante para el análisis exploratorio de los datos.

### 2.5 Pandas

Pandas es una de las librerías más importantes para el análisis y manipulación de datos en Python. Proporciona estructuras eficientes para almacenar información tabular y herramientas para limpiar, transformar y analizar datos.

En este proyecto se utilizó para cargar los archivos CSV, procesar la información y preparar los conjuntos de datos utilizados posteriormente en el análisis y modelado predictivo.

### 2.6 NumPy

NumPy es una librería especializada en computación numérica que proporciona estructuras de datos optimizadas para el almacenamiento y procesamiento de grandes cantidades de información.

Su integración con Pandas y Scikit-Learn facilita la ejecución de cálculos matemáticos y operaciones estadísticas necesarias en los proyectos de ciencia de datos.

### 2.7 Matplotlib

Matplotlib es una librería de visualización que permite generar gráficos de alta calidad para representar información de forma visual.

Durante el desarrollo del proyecto se empleó para elaborar gráficos estadísticos que facilitaron la comprensión de los patrones presentes en los datos históricos de Fórmula 1.

### 2.8 Seaborn

Seaborn es una librería basada en Matplotlib que proporciona herramientas avanzadas para la visualización estadística de datos.

Gracias a esta librería fue posible generar gráficos más atractivos y facilitar la identificación de tendencias, distribuciones y relaciones entre variables del dataset.

### 2.9 Scikit-Learn

Scikit-Learn es una de las principales librerías de aprendizaje automático desarrolladas para Python. Proporciona algoritmos de clasificación, regresión, agrupamiento y evaluación de modelos predictivos.

En este proyecto se utilizará para desarrollar y entrenar un modelo capaz de analizar información histórica de pilotos, escuderías y temporadas con el objetivo de predecir el posible ganador de una futura temporada del Campeonato Mundial de Fórmula 1.

### 2.10 Machine Learning

El Machine Learning o aprendizaje automático es una rama de la inteligencia artificial que permite a los sistemas aprender patrones a partir de datos históricos y realizar predicciones sobre eventos futuros.

En este trabajo se aplicarán técnicas de aprendizaje supervisado utilizando información histórica del campeonato para identificar relaciones entre variables de desempeño y estimar qué piloto tendría mayores probabilidades de ganar la siguiente temporada de Fórmula 1.
## 3. Descripción del Dataset

El dataset utilizado en este proyecto corresponde al conjunto de datos [Formula 1 World Championship (1950-2024)](https://www.kaggle.com/datasets/rohanrao/formula-1-world-championship-1950-2020), disponible en la plataforma Kaggle. Este dataset recopila información histórica completa del Campeonato Mundial de Fórmula 1 desde la temporada inaugural de 1950 hasta la temporada 2024.

La base de datos contiene información detallada sobre los principales elementos que intervienen en las competiciones de Fórmula 1, incluyendo pilotos, escuderías, circuitos, carreras, sesiones de clasificación, tiempos por vuelta, paradas en boxes, resultados de carrera y campeonatos.

La información se encuentra distribuida en múltiples archivos CSV relacionados mediante identificadores únicos, lo que permite modelar una estructura de base de datos relacional. Gracias a esta organización, es posible realizar consultas complejas y análisis históricos sobre el desempeño de pilotos, equipos y competiciones a lo largo de más de siete décadas.

### Principales tablas del dataset

- **drivers.csv:** información de los pilotos participantes.
- **constructors.csv:** datos de las escuderías o equipos.
- **circuits.csv:** información de los circuitos donde se desarrollan las carreras.
- **races.csv:** detalle de cada Gran Premio disputado.
- **results.csv:** resultados finales de las carreras.
- **qualifying.csv:** resultados de las sesiones de clasificación.
- **lap_times.csv:** tiempos registrados vuelta por vuelta.
- **pit_stops.csv:** información de las paradas en boxes.
- **driver_standings.csv:** clasificación de pilotos.
- **constructor_standings.csv:** clasificación de constructores.

### Características generales
- Formato original: Archivos CSV.
- Tipo de datos: Estructurados y relacionales.
- Fuente: Kaggle.
- Uso principal: análisis histórico, visualización de datos y predicción mediante técnicas de Machine Learning.

## 4. Descripción de los pasos realizados en el proyecto

El desarrollo del proyecto se llevó a cabo siguiendo una metodología de análisis de datos que permitió transformar información histórica del Campeonato Mundial de Fórmula 1 en conocimiento útil para la construcción de un modelo predictivo.

### 4.1 Obtención del dataset

Se seleccionó el dataset "Formula 1 World Championship (1950-2024)" disponible en la plataforma Kaggle. Este conjunto de datos contiene información histórica de pilotos, escuderías, circuitos, temporadas, clasificaciones, resultados de carreras, tiempos por vuelta y campeonatos desde 1950 hasta 2024.
Se seleccionó este dataset entre muchos, ya que la mayoría sabe lo que es la Fórmula 1 y era un archivo de tamaño mediano (24 MB). 

### 4.2 Exploración de los datos

Se realizó una revisión detallada de los archivos CSV contenidos en el dataset con el objetivo de identificar las diferentes tablas disponibles, sus atributos y las relaciones existentes entre ellas. Durante esta etapa se analizaron los tipos de datos, la cantidad de registros y la estructura general de la información.

### 4.3 Construcción de la base de datos

Con el fin de mejorar la organización y gestión de la información, se diseñó una base de datos relacional utilizando SQLite.

Se crearon las tablas correspondientes a pilotos, escuderías, circuitos, carreras y resultados, manteniendo las relaciones existentes en el dataset original mediante llaves primarias y foráneas.

### 4.4 Proceso ETL

Se desarrolló un proceso ETL (Extract, Transform and Load) para migrar la información desde los archivos CSV hacia la base de datos SQLite.

#### Extracción

Los datos fueron cargados desde los archivos CSV utilizando la librería Pandas.

#### Transformación

Se realizó la verificación y adecuación de los datos para asegurar su consistencia antes de ser incorporados a la base de datos.

#### Carga

Los registros transformados fueron almacenados en SQLite utilizando scripts desarrollados en Python.

### 4.5 Consultas SQL

Una vez creada la base de datos, se ejecutaron diversas consultas SQL para validar la correcta carga de la información y obtener estadísticas relevantes relacionadas con pilotos, equipos y temporadas.

### 4.6 Análisis exploratorio de datos

Se aplicaron técnicas de análisis exploratorio para comprender mejor el comportamiento histórico de la competición.

Durante esta etapa se identificaron tendencias relacionadas con:

- Pilotos con mayor cantidad de victorias.
- Escuderías más exitosas.
- Distribución de carreras por temporada.
- Evolución histórica del campeonato.
- Participación de pilotos y equipos.
- Resultados obtenidos en diferentes circuitos.

### 4.7 Visualizaciones generadas

Se desarrollaron diferentes gráficos utilizando las librerías Matplotlib para representar de manera visual la información contenida en el dataset.

### Visualización 1: Número de carreras por temporada

### Visualización 2: Pilotos con mayor número de participaciones

### Visualización 3: Distribución de posiciones finales

### Visualización 4: Circuitos con mayor número de carreras

### Visualización 5: Consulta desde SQLite

### 4.8 Desarrollo del modelo predictivo

Como etapa final del proyecto, se desarrollará un modelo de Machine Learning utilizando los datos históricos disponibles.

Para ello se seleccionarán variables relevantes asociadas al desempeño de pilotos y escuderías, tales como número de victorias, posiciones obtenidas, rendimiento histórico y resultados recientes.

Posteriormente, los datos serán divididos en conjuntos de entrenamiento y prueba para entrenar y evaluar el modelo predictivo.

### 4.9 Predicción del ganador de la próxima temporada

El objetivo principal del modelo consiste en estimar qué piloto tiene mayor probabilidad de convertirse en campeón de la siguiente temporada de Fórmula 1.

Para lograrlo, se utilizarán los registros históricos disponibles hasta la temporada más reciente, permitiendo que el algoritmo identifique patrones de rendimiento y tendencias competitivas.

Finalmente, el modelo generará una predicción del posible ganador de la próxima temporada, proporcionando además métricas de evaluación que permitan medir el nivel de confianza y precisión alcanzado por el sistema desarrollado.



## 5. Conclusiones

- Se utilizaron archivos CSV y SQLite.
- Se empleó Pandas para el análisis de datos.
- Se generaron visualizaciones con Matplotlib.

## 6. Bibliografía

- Formula 1 World Championship Dataset (Kaggle)
- Documentación de Pandas
- Documentación de SQLite
- Documentación de Matplotlib

