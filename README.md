# Análisis de ConnectaTel
Exploramos, limpiamos y analizamos tres bases de datos de la empresa de telecomunicaciones ConnectaTel para identificar patrones de uso, detectar comportamientos atípicos y comprender qué segmentos de clientes muestran necesidades diferenciadas.

# Objetivo del proyecto
- Identificar patrones de uso
- Detectar comportamientos atípicos
- Comprender qué segmentos de clientes muestran necesidades diferenciadas
- Utilizar análisis para optimizar la oferta comercial y mejorar la experiencia del usuario

# Datasets utilizados
`plans.csv`: los planes actuales (precio, minutos incluidos, GB incluidos, costo por extra).
`users_latam.csv`: información de clientes: edad, ciudad, fecha de registro, plan contratado.
`usage.csv`: el detalle de uso real: llamadas (duración) y mensajes (longitud).

# Etapas del análisis
1. Carga y exploración
2. Limpieza
3. Agregación
4. Segmentación
5. Visualización

# Principales hallazgos
⚠️ **Problemas detectados en los datos**
`users` tenía dos columnas con valores nulos:
- `city` con 469/4,000 filas u 11.7% del total.
- `churn_date` con 3534/4000 filas u 88.4% del total.

`usage` tenía dos columnas con valores nulos:
- `duration` con 22,076/40,000 filas o 55.2% del total.
- `length` con 17,896/40,000 filas o 44.7% del total.

También identificamos valores inválidos sentinels en las columnas `age`, `city`, y `reg_date` del dataframe `users`.
- Un valor imposible de -999 en `age`
- El sentinel `?` en `city`
- Fechas con años imposibles (2026) en `reg_date`

🔍 **Segmentos por Edad**
- Joven (< 30)
- Adulto (< 60)
- Adulto Mayor (> 60).

📊 **Segmentos por Nivel de Uso**
- Bajo uso (< 5 mensajes y < 5 llamadas)
- Uso medio (< 10 mensajes y < 10 llamadas)
- Alto uso (el resto)

➡️ Esto sugiere que ...
La cantidad de uso más común entre los clientes es aquellos con un **uso medio**, con alrededor de 3000 registros, y el segmento de edad más popular es el de **adulto** con alrededor de 2000 registros.

Estos segmentos son **imperativos para la empresa**, pues representan la mayor parte de su base clientes.

📊 **Outliers**
Los outliers en la cantidad de minutos de llamada son significativos, y podrían representar un nicho de clientes VIP que consumen más minutos por llamada.

La empresa tiene una oportunidad de acatarle a este nicho con nuevos planes o beneficios exclusivos para seguir incentivando su uso y fidelizar a los clientes.

💡 **Recomendaciones**
- Enfocar la mayor parte de esfuerzos comerciales en los clientes Adultos con un Uso Medio de los servicios de ConnectaTel.
- Existe una oportunidad para crear nuevos planes para los clientes VIP que consumen más minutos en sus llamadas.

# Cómo ejecutar el notebook
Herramientas necesarias son Python y las librerías de pandas, seaborn, numpy y matplotlib.
El código se puede correr en Jupyter Notebook.
