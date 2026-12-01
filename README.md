# Sprint-6-Final-An-lisis-ConnectaTel
Evaluación del comportamiento de los clientes en empresa de telecomunicaciones en LATAM

- El objetivo del proyecto es evaluar el comportamiento de los clientes de una empresa de telecomunicaciones en Latinoamérica, ConnectaTel en el año 2024. Respondiendo a las preguntas:
1. ¿Qué segmentos de clientes muestran mayor o menoro uso de llamadas y mensajes?
2. ¿Qué usuarios presentan valores atípicos que puedan indicar comportamientos inusuales, fraude o errores de registro?
3. ¿Cómo varía el uso según la edad y el tipo de plan contratado?
4. ¿Qué patrones pueden ayudar a diseñar mejores planes, optimizar la oferta y mejorar la satisfacción del cliente?
   
- **Se utilizaron los siguientes datasets:**
- plans.csv → información de los planes actuales (precio, minutos incluidos, GB incluidos, costo por extra)
- users.csv → información de los clientes (edad, ciudad, fecha de registro, plan, churn)
- usage.csv → detalle del uso real de los servicios (llamadas y mensajes)

-**Etapas realizadas en el análisis:** 
1. Carga de datos y vista rápida. Uso de .head()
2. Exploración de estructura de datos con .info() y .shape
3. Identificación de problemas de calidad de datos con .isna(),.sum(), .mean()
4. Detección de valores inválidos y sentinels con .describe(), value_counts()
5. Revisión y estandarización de fechas pd.to_datetime()
6. Limpieza básica de datos con pd.NA() y np.nan()
7. Corregir fechas imposibles y sentinels
8. Resumen estadístico de uso por usuario: número total de mensajes, número total de llamadas y total de minutos de llamadas
9. Resumen estadístico por usuario en 2024
10. Visualización de distribuciones: histogramas, boxplots para outliers y calculo de IQR
11. Segmentación de clientes por uso y edad: uso(bajo/medio/alto) --- edad(joven/adulto/adulto mayor)
12. Insight ejecutivo para Stakeholders
13. Análisis ejecutivo: problemas detectados en los datos, segmentos por edad, segmentos por nivel de uso y recomendaciones.
 
- **Para ver el proyecto dar click en 'Ver notebook en GitHub' al final del notebook.**
  
