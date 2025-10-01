# 🏡 Predicción de Precios de Casas - Ames Housing

Este proyecto participa en una competencia cuyo objetivo es **predecir el precio de venta de casas residenciales en Ames, Iowa**, utilizando un conjunto de datos rico en características. Con **79 variables explicativas** que describen diversos aspectos de las viviendas, se busca construir un modelo de regresión preciso que anticipe el valor de venta final.

---

## 🎯 Objetivo

Predecir el valor de la variable `SalePrice` para cada casa en el conjunto de prueba, basado en sus características.

---

## 📊 Conjunto de Datos

El conjunto de datos fue compilado por **Dean De Cock** como una herramienta educativa en ciencia de datos. Se considera una alternativa moderna al conocido dataset de viviendas de Boston.  
Contiene:

- 79 variables explicativas (numéricas, categóricas, ordinales).
- Información detallada sobre aspectos físicos y geográficos de cada casa (tamaño del lote, materiales, calidad, ubicación, antigüedad, etc.).

---

## 🧠 Habilidades a Desarrollar

- 🧱 **Ingeniería de características**: transformación de variables, manejo de valores nulos, codificación de categorías.
- 🌲 **Modelado de regresión avanzada**: uso de algoritmos como Random Forest, Gradient Boosting, XGBoost, LightGBM, etc.
- 📈 **Evaluación con métricas adecuadas** para regresión en precios logarítmicos.
- 🙏 **Expresiones de gratitud** (¡gracias Dean De Cock!).

---

## 📐 Evaluación

La métrica utilizada para evaluar el desempeño del modelo es el **Error Cuadrático Medio (RMSE)** entre los logaritmos del precio predicho y del precio real:
RMSE = √(1/n * Σ (log(y_pred) - log(y_real))²)
