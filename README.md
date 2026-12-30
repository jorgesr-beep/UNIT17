# UNIT17 · Data Science for Business Support

## Entrega L03

- [Notebook de evaluación](project/project-evaluation.ipynb)
- [Despliegue e informe](project/deploy/)
- [Notebook de modelado corregido](project/project-model.ipynb)
- [Datos y reproducción](project/README.md)

Proyecto de triaje para un SOC sobre flujos de red históricos de CICIDS2017.


###MEJORAS Y RECOMENDACIONES:

La prioridad es cerrar la brecha entre el objetivo operativo y lo que predicen los datos. El test obtiene un recall del 76,84 % y una FPR del 0,27 %: cumple el límite de falsas alertas, pero no la meta de recall superior al 95 %. Además, la comprobación de viernes baja el recall al 26,45 %. Por ahora, úsalo para triaje en sombra con revisión humana, no para bloqueo automático.

Análisis

Valida con cortes cronológicos por día o captura y, si es posible, con datos de otra organización. Las particiones aleatorias no bastan para medir cómo se comportará el modelo con tráfico futuro.
Reporta intervalos de confianza para recall y FPR, y desglosa resultados por tipo de ataque, día y volumen de alertas. La media global oculta fallos importantes: DoS Hulk representa el 64,7 % de los ataques omitidos en el test.
Amplía el EDA al resto de subtipos, además de BENIGN y DDoS. Examina también las 418.201 filas con grupos de predictores asociados a etiquetas incompatibles: esa ambigüedad limita lo que pueden distinguir las cuatro medidas.
Comprueba que la prevalencia y la mezcla de ataques de la muestra se parezcan a las del entorno de despliegue. Si difieren, pueden cambiar la precisión, la carga de alertas y el umbral.
Modelo

Separa la selección del umbral del ajuste de hiperparámetros. Aunque el notebook estima AP anidada, el umbral se elige con puntuaciones fuera de pliegue de una configuración seleccionada usando esos mismos pliegues. Una evaluación anidada completa o un conjunto separado de calibración daría una estimación más sólida.
Define los objetivos según la capacidad real del SOC: alertas por día y coste de falsos negativos y positivos. Comprueba que recall y FPR cumplen los límites con incertidumbre estadística.
Antes de probar modelos más complejos, incorpora variables operativas disponibles y justificadas, como protocolo, flags y métricas direccionales. Compara modelos simples y de árboles con los mismos cortes temporales, y revisa el recall por subtipo.
Despliegue

Alinea el alcance con los datos: el brief contempla bloquear IPs y analizar ventanas de cinco minutos, pero la muestra no incluye IP ni timestamp y el servicio devuelve una puntuación por flujo cerrado. Para soportar esa decisión, necesitas identidad y tiempo en la ingestión, además de agregación por IP y ventana. Hasta entonces, no actives bloqueos desde la API.
Mantén el modo sombra hasta validar con tráfico posterior de la organización. Mide latencia p95, errores, alertas por segmento y, cuando haya etiquetas del SOC, recall y FPR reales. Define una ruta de degradación a revisión manual y criterios claros para promover o revertir el modelo.
Antes de producción, añade controles de identidad y transporte adecuados al entorno, límites de solicitudes, trazabilidad de la versión del modelo y del umbral, y alertas de deriva. La verificación actual cubre paridad en 15 ejemplos y validación de entradas, pero no carga, disponibilidad ni evolución del rendimiento.
