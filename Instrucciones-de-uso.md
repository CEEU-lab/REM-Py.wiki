# Predictor de precios

Para la estimación de precios expresados en USD/M2 por parcela se disponibiliza el script denominado [predict_parcels.py](https://github.com/CEEU-lab/REM/blob/main/REM/prices/predict_parcels.py). La lógica de uso del mismo implica el siguiente conjunto de tareas:

1. **Descarga de patrones de oferta por tipología inmobiliaria**

Se decargan avisos de oferta del marketplace de Properaty. Estos se agrupan por tipo de producto inmobiliario (residencial/no residencial). Las propiedades ofertadas se representan mediante geometría de puntos.

2. **Cálculo del USD/M2 promedio por polígono**

Se reconstruyen patrones observados con precio de oferta a partir de geometrías de puntos previamente filtradas según el tipo de propiedad. Los valores observados se imputan al polígono de estimación (parcelas, manzanas, etc.)

3. ** Entrenamiento para resolución de problemas de regresión **

En la sección `notebooks` se facilitan ejemplos de simulación de precios para parcelas sin casos observados. Los notebooks de calibración tienen por objetivo exportar modelos entrenados que sirvan para la predicción de valores de referencia (USD/M2)
