# ConnectaTel — Análisis de datos y segmentación de clientes

## 📌 Descripción del proyecto

Este proyecto consiste en un análisis exploratorio de datos (EDA) de ConnectaTel, una empresa de telecomunicaciones que opera en México y Colombia.

El objetivo es analizar los patrones de uso de los servicios de llamadas y mensajes, identificar valores atípicos y segmentar a los clientes según sus características demográficas y comportamiento de consumo.

A través del análisis estadístico y la visualización de datos, se busca obtener información relevante que permita comprender mejor a los clientes y apoyar la toma de decisiones comerciales.

## 🎯 Objetivos

- Integrar y preparar datos provenientes de diferentes fuentes.
- Identificar y tratar valores faltantes e inconsistencias.
- Analizar la distribución del uso de llamadas y mensajes.
- Detectar valores atípicos mediante métodos estadísticos y visualizaciones.
- Segmentar clientes según su edad y nivel de uso.
- Identificar patrones de consumo y oportunidades de negocio.
- Formular recomendaciones para mejorar la oferta de planes.

## 📂 Datasets

El proyecto utiliza tres conjuntos de datos:

| Dataset | Descripción |
|---|---|
| `plans.csv` | Información sobre los planes disponibles, incluyendo precios, minutos, datos incluidos y costos adicionales. |
| `users_latam.csv` | Información de los clientes, como edad, ciudad, fecha de registro y plan contratado. |
| `usage.csv` | Registro del uso de los servicios, incluyendo llamadas y mensajes. |

## 🛠️ Herramientas y tecnologías

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook

## 🔍 Etapas del análisis

### 1. Preparación y limpieza de datos
- Exploración inicial de los datasets.
- Revisión de tipos de datos.
- Identificación de valores faltantes.
- Tratamiento de inconsistencias y preparación de los datos para el análisis.

### 2. Análisis exploratorio de datos (EDA)
- Análisis estadístico descriptivo.
- Distribución de llamadas y mensajes.
- Análisis de minutos consumidos.
- Comparación de patrones de uso según el tipo de plan.

### 3. Identificación de valores atípicos
- Visualización mediante boxplots.
- Aplicación del método del rango intercuartílico (IQR).
- Evaluación de valores extremos y decisión sobre su conservación.

### 4. Segmentación de clientes
- Clasificación de clientes según su nivel de uso: bajo, medio y alto.
- Segmentación por grupos de edad: joven, adulto y adulto mayor.
- Visualización de la distribución de los segmentos.

### 5. Insights y recomendaciones
- Interpretación de los patrones de consumo.
- Identificación de segmentos relevantes para el negocio.
- Elaboración de recomendaciones para optimizar los planes y mejorar la experiencia del cliente.

## 📊 Principales hallazgos

- El segmento de uso medio representa la mayor proporción de clientes.
- Los clientes de alto uso constituyen un segmento más reducido, pero relevante para evaluar oportunidades comerciales.
- El grupo de adultos concentra la mayor cantidad de clientes, seguido por los adultos mayores y los jóvenes.
- Se identificaron valores atípicos en las variables de uso, que fueron evaluados considerando su posible relación con comportamientos reales de consumo.

## 💡 Recomendaciones de negocio

- Evaluar planes con beneficios adicionales para clientes de alto consumo.
- Diseñar estrategias de fidelización para los segmentos de uso medio.
- Analizar la rentabilidad de los clientes según su nivel de uso y plan contratado.
- Utilizar la segmentación demográfica para desarrollar campañas comerciales más específicas.

## ▶️ Cómo ejecutar el proyecto

## ▶️ Cómo ejecutar el proyecto

1. Clona o descarga este repositorio.
2. Abre el notebook `S7 Version-Estudiante-Project-ConnectaTel.ipynb` en Google Colab o Jupyter Notebook.
3. Descarga los datasets originales desde la plataforma de TripleTen.
4. Carga los archivos `plans.csv`, `users_latam.csv` y `usage.csv` en el entorno de ejecución.
5. Ejecuta las celdas del notebook en orden para reproducir el análisis.

**Nota:** Los datasets no están incluidos en este repositorio. Deben obtenerse desde la fuente original del proyecto.

## 📁 Estructura del repositorio

```text
telecom-analysis/
│
├── S7 Version-Estudiante-Project-ConnectaTel.ipynb
└── README.md
```

*Nota: La carpeta `datasets/` representa la organización recomendada para los archivos de datos.*

## 👨‍💻 Autor

Gabriel Escalante

Proyecto desarrollado como parte de mi formación en análisis de datos, con enfoque en limpieza, exploración, visualización y segmentación de clientes utilizando Python.
