# Challenge 3 Telecom X parte 2
Telecom X es una empresa de telecomunicaciones y se trabajará en un proyecto específico de evasión de clientes. La empresa se está enfrentando a un alto índice de evasión de clientes, aún no han identificado el problema de esta evasión y necesita comprender los factores que llevan a la pérdida de clientes. La empresa quiere anticiparse al problema de la cancelación, desarrollar modelos predictivos capaces de prever qué clientes tienen  mayor probabilidad de cancelar sus servicios.

🧠 Objetivos del Desafío
* Preparar los datos para el modelado (tratamiento, codificación, normalización).
* Realizar análisis de correlación y selección de variables.
* Entrenar dos o más modelos de clasificación.
* Evaluar el rendimiento de los modelos con métricas.
* Interpretar los resultados, incluyendo la importancia de las variables.
* Crear una conclusión estratégica señalando los principales factores que influyen en la cancelación.

📂 Se carga el archivo CSV que contiene los datos tratados anteriormente en el Challenge 2.

🛠️ Preparación y transformación de los Datos, se elimina columnas que no aportan valor al análisis o a los modelos predictivos.

* Se elimina columna ID_cliente, 'Evasion_Titulos',	'tercera_edad','Socios' y 'Dependiente', Estas columna no ayudan en la predicción de la cancelación y pueden incluso perjudicar el desempeño de los modelos.

+ Se transforman las variables categóricas a formato numérico para hacerlas compatibles con los algoritmos de machine learning, se utiliza el método de codificación one-hot encoding.

* Se Calcula el porcentaje de los clientes que cancelaron en relación con los que permanecieron activos y se evalúa con las variables categóricas.

* Se normalizan o estandarizan los datos, trabajar con un modelo Dummy, KNN y Decision Tree.

🎯 Correlación y Selección de Variables para identificar relaciones entre las variables numéricas.

* Se genera la visualización de la matriz de correlación para identificar relaciones entre las variables numéricas y analizar las variables que muestran una mayor correlación con la cancelación.

* Se identifican las columas no que no son reelevantes para remover.
* Se transforman las columnas de tipo cadena para generar la correlación.
* Se investiga las variables específicas que se relacionan con la cancelación, como:
Tiempo de contrato (Antiguedad) × Cancelación
Gasto total × Cancelación
* Se Divide el conjunto de datos en entrenamiento y prueba para evaluar el rendimiento del modelo. Se división en 70% para entrenamiento y 30% para prueba y se utiliza stratify para obtener el mismo porcentaje de evasion.
* Se Crea modelo de Árbol de Decisión.
* Se Evalúa cada modelo utilizando las siguientes métricas:
** Exactitud (Acurácia)
** Precisión
** Recall
** F1-score
** Matriz de confusión


📋 Interpretación y Conclusiones

Después de elegir los modelos, se realiza el análisis de las variables más relevantes para la predicción de la cancelación:

Regresión Logística: Investiga los coeficientes de las variables, que muestran su contribución a la predicción de cancelación.

KNN (K-Nearest Neighbors): Observa cómo los vecinos más cercanos influyen en la decisión de clasificación. Las variables más impactantes pueden ser aquellas que más contribuyen a la proximidad entre los puntos de datos.

Random Forest: Utiliza la importancia de las variables proporcionada por el modelo. Random Forest calcula la importancia basándose en cómo cada variable contribuye a la reducción de la impureza durante las divisiones de los árboles.

SVM (Support Vector Machine): En el SVM, las variables más relevantes son aquellas que influyen en la frontera de decisión entre las clases. Puedes analizar los coeficientes de los vectores de soporte para entender qué variables tienen mayor impacto.

Otros Modelos: Dependiendo del modelo elegido, considera el análisis de métricas específicas para comprender la relevancia de las variables. Por ejemplo, coeficientes en modelos lineales, pesos en redes neuronales, o la importancia relativa en técnicas de boosting (como XGBoost).

Conclución: Se destaca que los factores que más influyen en la cancelación, son basándose en las variables seleccionadas y en el rendimiento de cada modelo.







