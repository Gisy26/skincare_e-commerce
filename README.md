# 🌿 Skincare E-commerce Analytics & Retention

## 📁 Descripción
Este proyecto analiza el rendimiento comercial y el comportamiento de compra de un e-commerce de skincare. El objetivo principal es identificar las causas raíz detrás de una contracción en las ventas anuales y proponer estrategias basadas en datos para mitigar la fuga de clientes de alto valor (Churn Analysis).

El análisis abarca desde la ingesta de datos crudos hasta el modelado avanzado de retención y el diseño de una interfaz optimizada para la toma de decisiones ejecutivas.

---

## 📁 Dataset
**Fuente:** Dataset público de Kaggle (https://www.kaggle.com/datasets/kaushalvyas16/d2c-skincare-e-commerce-analytics-dataset)) (Datos transaccionales de ventas, registros de clientes y métricas de calidad).

**Tamaño:** Datos consolidados de los períodos 2024 y 2025.

**Variables clave:** Customer_Segment (Frecuente, Ocasional, VIP), Order_Status, Return_Reason (Skin irritation, Damaged packaging, etc.), Sales_Channel (Website, Mobile App, Marketplace) y State/City.

---

## 🔧 Herramientas utilizadas
**Snowflake:** Carga, limpieza de archivos crudos y estructuración de la base de datos mediante SQL.

**Power BI:** Conexión al data warehouse, modelado de datos (esquema estrella), cálculo de métricas dinámicas con DAX y diseño de la interfaz visual.

**Markdown:** Documentación técnica del repositorio.

---

## 🛠️ Proceso de trabajo
1. Ingesta y Limpieza en Snowflake: Carga de archivos CSV crudos, normalización de tipos de datos y manejo de valores nulos.

2. Modelado en Power BI: Creación de un modelo en estrella relacionando tablas de hechos (FACT_ORDERS, FACT_RETURNS, FACT_REVIEWS) con dimensiones (DIM_CUSTOMERS, DIM_PRODUCTS, CALENDARIO).

3. Cálculo de Métricas (DAX): Uso avanzado de contextos de filtro y funciones de conjuntos (INTERSECT, EXCEPT, HASONEVALUE) para aislar el comportamiento de clientes recurrentes, perdidos y nuevos de forma dinámica.

4. Data Storytelling y Diseño: Rediseño de la interfaz aplicando jerarquía visual, KPI anchors y una paleta de colores cálida y botánica integrada con el negocio.

5. Análisis de Negocio: Extracción de hallazgos clave e hipótesis comerciales.

---

## 💡 Insights
Contracción Anual: Se identificó una reducción del 6.5% en las ventas de 2025, explicada principalmente por baches comerciales en las temporadas intermedias de clima adverso (monzones).

Fuga de Clientes: Aunque los clientes Frecuentes sostienen el 79% de los ingresos, la base general se achicó en 2025 debido a que la fuga de clientes históricos (111 perdidos) superó a los nuevos atraídos (94 nuevos).

Calidad y Retención: El principal motivo de devolución de los productos estrella (sérums) es la irritación de la piel (Skin irritation), llegando a tasas críticas del 7.14% en productos específicos. Esto impacta directamente en el Churn y la pérdida de fidelidad de los compradores.

## 🚀 Propuestas Estratégicas Presentadas:
Lanzar una campaña de "fidelización de rescate" apuntando con nombre y apellido a reactivar a los grandes compradores históricos perdidos.

Usar los Marketplaces como estrategia de testeo logístico para expandir la marca hacia las regiones del norte y este que hoy están inactivas en el mapa.

---

## 🖼️ Dashboard

![Dashboard](capturas/gráfico1.jpeg)

![Dashboard](capturas/gráfico2.jpeg)

![Dashboard](capturas/gráfico4.jpeg)

![Dashboard](capturas/gráfico3.jpeg)
