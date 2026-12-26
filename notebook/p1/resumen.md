# Resumen Ejecutivo

## 📈 Proyecto: Predicción del IMACEC Chileno mediante Redes Recurrentes

### 1. El Desafío Univariado (Etapa 10: Pronóstico del Futuro)
* **Variable Única:** Se utilizó exclusivamente el **IMACEC Total** histórico (Índice Mensual de Actividad Económica de Chile) como serie univariada para auto-proyectar el comportamiento macroeconómico futuro.
* **Horizonte de Predicción:** El modelo final se reentrenó con el 100% de la serie histórica disponible (Enero 1996 - Septiembre 2026, 369 observaciones) para proyectar escenarios fuera de muestra hacia el futuro posterior a finales de 2026.

### 2. La Red Recurrente Final Usada
Tras la fase de optimización sistemática y ajuste fino de hiperparámetros, la arquitectura seleccionada fue:
* **Modelo:** **SimpleRNN Apilada** (Red Neuronal Recurrente Convencional de 2 capas).
* **Hiperparámetros Óptimos:**
  * **Horizonte Corto (H=1):** Ventana de entrada de **48 meses** (Look-back), Learning Rate de `0.003` y Batch Size de `16`.
  * **Horizonte Medio (H=7):** Ventana de entrada de **72 meses** (Look-back), Learning Rate de `0.0003` y Batch Size de `16`.
* **Unidades de Memoria:** 32 unidades por capa con control de gradiente (`clipnorm=1.0`).

### 3. Resultados Finales y Revelación Metodológica (The Benchmark Reality)
Al evaluar el desempeño real en el conjunto de prueba (datos nunca antes vistos por la red), se extrae una de las lecciones más valiosas para la comunidad de Ciencia de Datos y Finanzas:

* **Horizonte 1 Mes (H=1):**
  * **RNN Final:** RMSE de **8.53** puntos.
  * **Línea Base Estacional (Seasonal Naive):** RMSE de **2.98** puntos.
  * *Resultado:* El error de la red neuronal fue un **186.4% mayor** que el estimador estacional simple.

* **Horizonte 7 Meses (H=7):**
  * **RNN Final:** RMSE de **9.77** puntos.
  * **Línea Base Estacional:** RMSE de **2.86** puntos.
  * *Resultado:* El error de la red neuronal fue un **176.0% mayor** que el estimador estacional simple.

### 4. Lecciones Clave para la Infografía (Insights para LinkedIn)
1. **El Principio de Parsimonia:** Un modelo simple sin parámetros (Estacional) que copia el patrón del año anterior superó a la inteligencia artificial compleja debido a la naturaleza determinista de la estacionalidad en Chile (caídas severas en febrero por vacaciones y picos en diciembre).
2. **Escasez de Datos (Data Scarcity):** Las redes neuronales profundas (*Deep Learning*) requieren miles de registros para generalizar eficientemente. 369 observaciones mensuales limitan su capacidad, llevando a la red a memorizar ruido en lugar de patrones de tendencia puros.
3. **La Necesidad de Variables Exógenas:** Al limitarse a un enfoque univariado, el modelo carece de contexto clave como el precio del cobre, tasas de interés e inflación para anticipar quiebres estructurales en el ciclo económico.
