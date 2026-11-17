# Análisis de Datos del Campeonato Mundial de Fórmula 1

## 1. Introducción

El presente proyecto tiene como objetivo analizar información histórica del Campeonato Mundial de Fórmula 1 utilizando herramientas de ciencia de datos.

## 2. Marco Teórico

### Pandas

Pandas es una biblioteca de Python utilizada para la manipulación y análisis de datos estructurados mediante DataFrames.

### SQLite

SQLite es un sistema de gestión de bases de datos relacional ligero que almacena la información en un único archivo.

### Matplotlib

Matplotlib es una biblioteca de visualización de datos que permite generar gráficos estadísticos y exploratorios.

## 3. Descripción del Dataset

Se utilizó el dataset "Formula 1 World Championship (1950-2024)".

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

**Análisis de Datos del Campeonato Mundial de Fórmula 1**
1. Introducción
El presente proyecto tiene como objetivo analizar información histórica del Campeonato Mundial de Fórmula 1 utilizando herramientas de ciencia de datos. Se empleó JupyterLab como plataforma de desarrollo, archivos CSV como fuente inicial de datos y una base de datos SQLite para el almacenamiento estructurado de la información.

2. Marco Teórico
Pandas
Pandas es una biblioteca de Python utilizada para la manipulación y análisis de datos estructurados mediante DataFrames.

SQLite
SQLite es un sistema de gestión de bases de datos relacional ligero que almacena la información en un único archivo.

Matplotlib
Matplotlib es una biblioteca de visualización de datos que permite generar gráficos estadísticos y exploratorios.

3. Descripción del Dataset
Se utilizó el dataset "Formula 1 World Championship (1950-2024)", que contiene información histórica de:

Pilotos
Carreras
Circuitos
Equipos constructores
Clasificaciones
Resultados de carrera
Archivos principales utilizados:

drivers.csv
races.csv
results.csv
circuits.csv
qualifying.csv
4. Descripción de los pasos realizados
Paso 1: Carga de los datos
Los archivos CSV fueron cargados mediante la biblioteca Pandas para realizar su exploración y análisis.

Paso 2: Creación de la base de datos
Los archivos CSV fueron almacenados en una base de datos SQLite denominada formula1.db utilizando la función to_sql() de Pandas.

Paso 3: Consulta de información
Se realizaron consultas sobre los datos almacenados tanto en los archivos CSV como en la base de datos SQLite.

Paso 4: Generación de visualizaciones
Se empleó Matplotlib para construir gráficos que permitieron explorar y comprender mejor el comportamiento de los datos.

4.1 Visualizaciones Generadas
Visualización 1: Número de carreras por temporada
Se observó una tendencia creciente en la cantidad de carreras disputadas por temporada a lo largo de la historia de la Fórmula 1.

Visualización 2: Pilotos con mayor número de participaciones
Se identificaron los pilotos con mayor cantidad de participaciones en competencias oficiales.

Visualización 3: Distribución de posiciones finales
Se analizó la frecuencia de las posiciones finales obtenidas por los pilotos.

Visualización 4: Circuitos con mayor número de carreras
Se identificaron los circuitos que han albergado un mayor número de eventos.

Visualización 5: Consulta desde SQLite
Se generó una visualización utilizando información recuperada mediante consultas SQL desde la base de datos SQLite.

5. Conclusiones
Pandas facilitó la carga, transformación y análisis de los datos.
SQLite permitió centralizar la información en una base de datos estructurada.
Las visualizaciones permitieron identificar patrones históricos en el campeonato de Fórmula 1.
La integración entre CSV, SQLite y Python resultó eficiente para el análisis exploratorio de datos.
6. Bibliografía
Formula 1 World Championship Dataset (Kaggle)
Documentación Oficial de Pandas
Documentación Oficial de SQLite
Documentación Oficial de Matplotlib
