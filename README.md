# 🌍 CO₂ Emissions — Exploratory Data Analysis (EDA)

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-11557C?style=for-the-badge&logo=python&logoColor=white)
![Seaborn](https://img.shields.io/badge/Seaborn-76B900?style=for-the-badge&logo=python&logoColor=white)
![Google Colab](https://img.shields.io/badge/Google%20Colab-F9AB00?style=for-the-badge&logo=googlecolab&logoColor=white)

## 📌 1. Descripción del proyecto

Este proyecto consiste en realizar un **Análisis Exploratorio de Datos (EDA)** sobre las emisiones de CO₂ a nivel mundial, utilizando datos publicados por [Our World in Data](https://ourworldindata.org/co2-and-greenhouse-gas-emissions).

El objetivo principal es explorar la evolución de las emisiones de dióxido de carbono a lo largo del tiempo, identificar diferencias entre países y analizar su relación con otros indicadores, como la población y el consumo energético.

A través de Python y sus principales librerías de análisis de datos, se lleva a cabo un proceso de exploración, limpieza, transformación, análisis y visualización de los datos.

## 🎯 2. Objetivos del análisis

Los objetivos principales de este proyecto son:

- Explorar la evolución histórica de las emisiones de CO₂.
- Identificar los países con mayores niveles de emisiones.
- Analizar las diferencias en las emisiones per cápita.
- Investigar la relación entre las emisiones de CO₂ y el consumo energético.
- Clasificar los niveles de emisiones para facilitar las comparaciones.
- Identificar patrones, tendencias y posibles relaciones entre variables.

## 📂 3. Dataset

**Fuente:** Our World in Data (OWID).

**Dataset:** CO₂ and Greenhouse Gas Emissions.

El conjunto de datos contiene información histórica sobre emisiones de CO₂, consumo energético, población, PIB y otros indicadores relacionados con el cambio climático.

### Características del dataset original

| Característica | Información |
|---|---|
| Registros | 56.269 |
| Columnas | 79 |
| Entidades | 259 |
| Periodo temporal | 1750–2025 |
| Formato | CSV |

Entre las variables utilizadas durante el análisis destacan:

| Variable | Descripción |
|---|---|
| `country` | País o entidad geográfica |
| `year` | Año del registro |
| `iso_code` | Código identificativo |
| `population` | Población |
| `gdp` | Producto Interior Bruto |
| `co2` | Emisiones totales de CO₂ |
| `co2_per_capita` | Emisiones de CO₂ por habitante |
| `energy_per_capita` | Consumo energético por habitante |

## 🛠️ 4. Herramientas y tecnologías

Para desarrollar el proyecto se han utilizado las siguientes herramientas:

- **Python:** lenguaje de programación utilizado para el análisis.
- **Google Colab:** entorno de desarrollo y ejecución del notebook.
- **Pandas:** manipulación, limpieza y análisis de datos.
- **NumPy:** operaciones numéricas.
- **Matplotlib:** creación de visualizaciones.
- **Seaborn:** representación gráfica y análisis de distribuciones.

## 🔍 5. Desarrollo del análisis

El proyecto se ha desarrollado siguiendo diferentes etapas:

### 5.1. Carga y exploración inicial

- Importación de las librerías necesarias.
- Carga del dataset.
- Inspección de las primeras y últimas filas.
- Comprobación de las dimensiones del conjunto de datos.
- Identificación de las columnas y sus tipos de datos.
- Análisis inicial de los valores ausentes y duplicados.

### 5.2. Limpieza de datos

Se ha realizado una revisión de la calidad del conjunto de datos para identificar posibles problemas que pudieran afectar al análisis.

Las tareas incluyen:

- Comprobación de valores nulos.
- Detección de registros duplicados.
- Revisión de los tipos de datos.
- Selección de las variables relevantes para el estudio.
- Preparación del DataFrame para los análisis posteriores.

### 5.3. Análisis univariante

Se han estudiado variables individuales para comprender su distribución y comportamiento.

Se han utilizado estadísticas descriptivas para observar medidas como la media, mediana, desviación estándar, valores mínimos y máximos.

### 5.4. Análisis bivariante y multivariante

Se han estudiado las relaciones entre diferentes variables para identificar patrones y posibles asociaciones.

Se han realizado:

- Tres operaciones de filtrado para estudiar subconjuntos específicos de información.
- Tres agrupaciones mediante `groupby()` y/o `pivot_table()`.
- Comparaciones entre países, años y niveles de emisiones.
- Análisis de la relación entre emisiones de CO₂ y consumo energético.

### 5.5. Creación de nuevas variables

Se ha creado una nueva columna denominada `nivel_emisiones`.

Esta variable clasifica los registros en tres categorías:

- **Bajas:** nivel inferior de emisiones.
- **Medias:** nivel intermedio de emisiones.
- **Altas:** nivel superior de emisiones.

La clasificación se realiza utilizando terciles, permitiendo dividir los datos en tres grupos y facilitar la comparación entre distintos niveles de emisiones.

## 📊 6. Visualizaciones

Para facilitar la interpretación de los resultados se han desarrollado diferentes representaciones gráficas:

### Evolución de las emisiones mundiales

Gráfico de líneas que permite observar cómo han evolucionado las emisiones globales de CO₂ a lo largo del tiempo.

### Top 10 de países con mayores emisiones

Gráfico de barras horizontales que permite identificar y comparar los diez países con mayores emisiones de CO₂ en el último año disponible en el análisis.

### Distribución de emisiones per cápita

Histograma con 30 intervalos y curva KDE para estudiar la distribución de las emisiones de CO₂ por habitante, considerando los valores positivos.

## 💡 7. Principales aspectos analizados

A través del análisis se han abordado diferentes cuestiones:

- La evolución histórica de las emisiones de CO₂ y su crecimiento a lo largo del tiempo.
- Las diferencias existentes entre países en cuanto a emisiones totales.
- La importancia de distinguir entre emisiones totales y emisiones per cápita.
- La relación entre consumo energético y emisiones.
- La utilidad de clasificar los registros en diferentes niveles de emisiones para facilitar su comparación.

## 📝 8. Conclusiones

Este proyecto permite aplicar técnicas de análisis exploratorio de datos a un problema de relevancia global como es el cambio climático.

El trabajo pone de manifiesto la importancia de explorar y preparar correctamente los datos antes de realizar interpretaciones, así como de utilizar diferentes técnicas de agrupación, filtrado y visualización para obtener información relevante.

También permite comprobar que las emisiones totales y las emisiones per cápita ofrecen perspectivas diferentes y complementarias a la hora de estudiar el impacto de cada país.

Finalmente, el proyecto ha permitido poner en práctica conocimientos de Python, Pandas y visualización de datos, desarrollando un flujo de trabajo completo de análisis exploratorio.


## 👩‍💻 10. Autoras

**Jennifer** 

**Alejandra** 

**Daniela**

**Fiorella**

**Ana**

**Olena**

**Maria Jesus**



Este proyecto forma parte de mi proceso de aprendizaje y desarrollo de habilidades en análisis de datos.

---


⭐ *Proyecto desarrollado como parte de mi formación en análisis de datos.*
