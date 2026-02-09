
# 📊 Análisis Avanzado de Sistemas Agro-Energéticos
**Series de Tiempo · Redes · Señales · Causalidad · Modelado Predictivo**

## 📌 Descripción del Proyecto

Este repositorio presenta un análisis técnico avanzado aplicado a sistemas **agro-energéticos**, integrando datos de sensores IoT agrícolas y variables operativas de una red eléctrica.

El objetivo es **extraer insights accionables** a partir de datos espaciales, temporales y estructurales, utilizando técnicas de ciencia de datos, análisis de señales y modelado estadístico, respondiendo a las preguntas planteadas en el challenge semanal.

---

## 🎯 Objetivos

- Analizar la distribución **geoespacial** de sensores agrícolas.
- Evaluar la **estacionariedad** de variables energéticas críticas.
- Aplicar **windowing** para caracterizar series no estacionarias.
- Medir la **calidad de señales IoT** mediante SNR y FFT.
- Identificar **nodos críticos** en una red eléctrica usando teoría de grafos.
- Determinar relaciones de **causalidad temporal** entre variables eléctricas.
- Construir un **modelo predictivo ARIMAX** con variables exógenas.

---
## 🧪 Metodología

### 1️⃣ Visualización Geo-Temporal (Agro)
- Uso de `plotly.express.scatter_mapbox`
- Relación entre NDVI y humedad
- Análisis espacial para decisiones agrícolas focalizadas

### 2️⃣ Series de Tiempo (Energía)
- Test ADF (Augmented Dickey-Fuller)
- Identificación de no estacionariedad
- Justificación de modelos avanzados

### 3️⃣ Windowing
- Media y varianza móvil
- Detección de cambios estructurales

### 4️⃣ Análisis de Señales
- Cálculo de **Signal-to-Noise Ratio (SNR)**
- Transformada Rápida de Fourier (FFT)
- Evaluación de calidad de sensores IoT

### 5️⃣ Análisis de Redes
- Construcción de grafo dirigido
- Métricas:
  - Grado
  - Betweenness Centrality
- Identificación de activos críticos

### 6️⃣ Causalidad de Granger
- Análisis de causalidad temporal entre variables eléctricas
- Identificación de rezagos significativos
- Implicaciones operativas y preventivas

### 7️⃣ Modelado Predictivo (ARIMAX)
- Variable objetivo: Demanda energética
- Variables exógenas:
  - Temperatura
  - Centralidad del nodo crítico
- Evaluación mediante AIC

---

## 📈 Resultados Clave

- La demanda energética **no es estacionaria**.
- Las señales IoT presentan **alta calidad** (SNR ≈ 27 dB).
- Existen **nodos críticos** con alto impacto sistémico.
- Se detectó **causalidad temporal significativa** a partir de ciertos rezagos.
- El modelo ARIMAX mejora al incluir variables estructurales.

---

## 🧠 Valor para la Toma de Decisiones

- Soporte para **mantenimiento predictivo**.
- Identificación de riesgos operativos en redes energéticas.
- Optimización agrícola basada en evidencia espacial.
- Integración de datos IoT, redes y series de tiempo en un solo marco analítico.

---

## 🛠️ Tecnologías Utilizadas

- Python 3.x  
- Pandas, NumPy  
- Plotly, Matplotlib  
- SciPy  
- Statsmodels  
- NetworkX  

