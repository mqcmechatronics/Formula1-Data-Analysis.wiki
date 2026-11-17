En la wiki del repositorio de GitHub se debe crear el siguiente informe:
1. Introducción / 2. Marco teórico de las tecnologías/librerías usadas / 3. Descripción del dataset usado / 4. Descripción de los pasos realizados en el proyecto / 4.1. Incluir una breve descripción de las visualizaciones generadas / 5. Conclusiones / 6. Bibliografía

# Trabajo académico final escrito: Análisis de datos del Campeonato Mundial de Fórmula 1
**Autores**
- Marcelo Jaime Quispe Ccachuco
- Víctor Hugo Chirinos Barrios
## 1. Introducción

La Fórmula 1 es la máxima categoría del automovilismo mundial y genera una gran cantidad de información relacionada con pilotos, escuderías, circuitos, carreras y resultados históricos. El análisis de estos datos permite identificar patrones de comportamiento y desarrollar modelos predictivos que contribuyan a la toma de decisiones basada en datos.

El presente proyecto tiene como objetivo desarrollar un sistema de análisis y predicción utilizando información histórica del campeonato mundial de Fórmula 1. Para ello, se empleó un dataset obtenido de Kaggle, el cual fue almacenado en una base de datos SQLite para facilitar su consulta y procesamiento. Posteriormente, se realizaron tareas de análisis exploratorio, visualización de datos y modelado predictivo mediante herramientas de ciencia de datos en Python.

## 2. Marco Teórico

### Pandas

Pandas es una biblioteca de Python utilizada para la manipulación y análisis de datos estructurados mediante DataFrames.

### SQLite

SQLite es un sistema de gestión de bases de datos relacional ligero que almacena la información en un único archivo.

### Matplotlib

Matplotlib es una biblioteca de visualización de datos que permite generar gráficos estadísticos y exploratorios.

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

### Aplicación en el proyecto

Para el desarrollo del proyecto, los archivos CSV fueron importados y almacenados en una base de datos SQLite con el fin de facilitar la gestión, consulta y análisis de la información mediante lenguaje SQL. Posteriormente, estos datos fueron procesados utilizando Python y diversas librerías de ciencia de datos para llevar a cabo tareas de análisis exploratorio, visualización de datos y modelado predictivo.

### Características generales

- Período cubierto: 1950 - 2024.
- Dominio: Automovilismo deportivo (Fórmula 1).
- Formato original: Archivos CSV.
- Tipo de datos: Estructurados y relacionales.
- Fuente: Kaggle.
- Uso principal: análisis histórico, visualización de datos y predicción mediante técnicas de Machine Learning.

## 4. Descripción de los Pasos Realizados

### Paso 1: Carga de los datos

### Paso 2: Creación de la base de datos SQLite

### Paso 3: Consultas SQL

### Paso 4: Generación de visualizaciones

## 4.1 Visualizaciones Generadas

### Visualización 1: Número de carreras por temporada

### Visualización 2: Pilotos con mayor número de participaciones

### Visualización 3: Distribución de posiciones finales

### Visualización 4: Circuitos con mayor número de carreras

### Visualización 5: Consulta desde SQLite

## 5. Conclusiones

- Se utilizaron archivos CSV y SQLite.
- Se empleó Pandas para el análisis de datos.
- Se generaron visualizaciones con Matplotlib.

## 6. Bibliografía

- Formula 1 World Championship Dataset (Kaggle)
- Documentación de Pandas
- Documentación de SQLite
- Documentación de Matplotlib

