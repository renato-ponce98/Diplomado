# 📚 Guía de Estudio: Fundamentos de Aprendizaje Automático

Como desarrollador de software, muchos de estos conceptos te resultarán lógicos, pero la clave de esta primera etapa es entender el **cambio de paradigma** en la forma en que construimos soluciones. 

Aquí tienes el resumen estructurado de la Unidad 1 y el Taller Práctico, destacando lo más importante y con ejemplos para aterrizar la teoría.

---

## 🧠 Parte 1: Teoría y Conceptos Base

### 1. El Cambio de Paradigma: ¿Qué es el Machine Learning (ML)?
Históricamente, Arthur Samuel definió el ML en 1959 como *la capacidad de un sistema para aprender sin ser programado explícitamente*. En nuestro mundo de desarrollo, esto representa un giro de 180 grados:

* **Programación Tradicional:** Nosotros escribimos las reglas (el algoritmo) y le pasamos los datos para obtener un resultado (el *output*).
* **Machine Learning:** Le entregamos a la máquina los datos históricos y los resultados esperados (*outputs*), y la máquina se encarga de "aprender" y generar las reglas (el algoritmo).

> **💡 Ejemplo Práctico: Detección de SPAM**
> * **Tradicional:** Escribes cientos de condicionales `if/else` (si contiene "oferta", si viene de un remitente desconocido, etc.). Es tedioso e imposible cubrir todo.
> * **Machine Learning:** Le das al programa 10,000 correos etiquetados como "SPAM" y 10,000 como "NO SPAM". El algoritmo analiza patrones matemáticos y crea su propia regla para clasificar correos nuevos.

### 2. Aclarando Términos: ML vs. Data Science vs. Big Data
Es muy común confundir estos términos, pero en realidad se complementan formando un ecosistema:

* **Big Data:** Se refiere al almacenamiento, gestión y procesamiento de colecciones de datos masivas, que llegan rapidísimo y en formatos muy variados (texto, imágenes, transacciones).
* **Ciencia de Datos (Data Science):** Es la disciplina general que usa métodos científicos, algoritmos (incluyendo ML) y conocimiento del negocio para extraer valor de los datos y tomar decisiones.
* **Machine Learning (ML):** Es la herramienta o técnica algorítmica específica (dentro de la Inteligencia Artificial y usada por la Ciencia de Datos) que aprende de esos datos.

> **💡 Ejemplo Práctico: Netflix**
> * **Big Data:** Los millones de clics, pausas y búsquedas que hacen los usuarios cada segundo.
> * **Data Science:** El objetivo de entender qué géneros retienen más a la audiencia para decidir qué series producir. 
> * **Machine Learning:** El motor de recomendaciones específico que aprende de tu historial para sugerirte tu próxima película favorita.

### 3. Los 2 Grandes Tipos de Aprendizaje Automático
Aunque existen más categorías, los problemas de ML en las organizaciones suelen dividirse en dos grandes familias:

1.  **Aprendizaje Supervisado (Predictivo):** Los datos con los que entrenamos al modelo tienen una "etiqueta" o resultado conocido. Se usa para predecir.
    * **Clasificación:** Predecir una categoría discreta *(Ej: ¿Este cliente va a cancelar su suscripción? Sí/No)*.
    * **Regresión:** Predecir un número continuo *(Ej: ¿Cuál será la estimación de ventas del próximo mes?)*.
2.  **Aprendizaje No Supervisado (Descriptivo):** Los datos no tienen etiquetas. La máquina busca estructuras ocultas o anomalías por su cuenta.
    * **Clustering (Agrupamiento):** Agrupar datos similares *(Ej: Segmentar automáticamente a los clientes del gimnasio en distintos perfiles basados en sus rutinas, sin saber de antemano cuántos perfiles hay)*.

### 4. ¿Cómo abordamos un proyecto? (Ciclo CRISP-DM)
Hacer ML no es solo tirar código; es un proceso iterativo y cíclico adaptado al mundo empresarial llamado **CRISP-DM**. Sus 6 fases son:

1.  **Entender el negocio:** ¿Qué problema queremos resolver?
2.  **Entender los datos:** ¿Qué información tenemos disponible?
3.  **Preparar los datos:** Limpiar y organizar (suele ser la fase que más tiempo toma).
4.  **Modelado:** Aplicar los algoritmos de Machine Learning.
5.  **Evaluación:** ¿El modelo realmente resuelve el problema inicial?
6.  **Despliegue:** Poner el modelo en producción para que se use en el mundo real.

---

## 💻 Parte 2: Taller de Python - De la Teoría a la Práctica

Este taller introductorio es el puente necesario para pasar de los conceptos abstractos a la construcción real de modelos utilizando Python.

### 1. Python Básico y Listas: Los bloques de construcción
En el **paradigma de Machine Learning**, seguimos necesitando un lenguaje para "entregarle" los datos a la máquina y configurar los algoritmos. Las listas y las variables son las estructuras de datos más básicas donde empezaremos a almacenar nuestras observaciones antes de pasarlas por un modelo predictivo.

**Ejercicios de Operaciones Básicas:**
```python
# 1. Guarde el valor de 5^2 + 1 en una variable
variable3 = (5 ** 2) + 1
print(f'Variable 3 = {variable3}') # Resultado: 26

# 2. Indique si el valor pertenece al rango [20; 30]
pertenece = (variable3 >= 20) & (variable3 <= 30)
print(f'¿Pertenece al rango?: {pertenece}') # Resultado: True
```
---
# 📊 Unidad 2: Preparación y Limpieza de Datos (Data Preparation)

En las fases de **Entendimiento de Datos (Data Understanding)** y **Preparación de Datos (Data Preparation)** del esquema CRISP-DM, el objetivo principal es ensuciarse las manos arreglando la información. 

## 1. La realidad: Los datos vienen sucios
**Premisa fundamental:** Calidad de datos = Calidad de resultados.
En el mundo real, los datos no vienen perfectos; suelen ser ruidosos, incompletos y tener valores atípicos. Por eso es vital el **Análisis Exploratorio de Datos (EDA)** y el preprocesamiento, para evitar que el modelo aprenda "basura".

* **Estructura:** Organizamos la información en una tabla donde cada fila es una **observación/registro**, y cada columna es un **atributo/característica**.
* **Target:** Definimos una variable "objetivo" que es lo que queremos que el modelo aprenda a predecir.

### 💻 Práctica en Python (Pandas)
Usamos comandos de `pandas` para inspeccionar la "salud" del DataFrame (EDA):
* `df.info()` y `df.isnull().sum()`: Descubre cuántos valores nulos (vacíos) hay en cada columna.
* `df.describe()`: Muestra el resumen estadístico (media, máximos, mínimos) para detectar anomalías a simple vista (ej. una edad de 200 años).

---

## 2. Tratamiento de Valores Perdidos (Missing Values)
Es muy común que falten datos en nuestras tablas. Tenemos dos caminos principales:

1. **Omisión:** Eliminamos la fila entera o la variable si tiene demasiados vacíos. Su riesgo es la pérdida de datos valiosos.
2. **Imputación:** Rellenamos el vacío usando la media, la mediana, o un valor constante/aleatorio. Su riesgo es alterar la distribución real de esa variable.

> **💡 Ejemplo:** En una BD de clientes bancarios falta la edad de un titular.
> * *Omisión:* Borras a ese cliente de tu análisis.
> * *Imputación:* Calculas el promedio de edad del resto (ej. 35 años) y se lo asignas.

### 💻 Práctica en Python (Pandas / Scikit-Learn)
* **Omisión:** `df.dropna()` elimina cualquier fila con un dato vacío.
* **Imputación básica:** `df.fillna(df['columna'].mean())` rellena con el promedio.
* **Imputación avanzada:** Se utiliza la clase `SimpleImputer` de `scikit-learn` para automatizar procesos en pipelines.

---

## 3. Valores Atípicos (Outliers)
Los outliers son datos que tienen características muy distintas a la gran mayoría y pueden distorsionar el análisis. Al encontrarlos, podemos mantenerlos, eliminarlos o reemplazarlos.

> **💡 Ejemplo:** En una clase universitaria, el salario promedio part-time es de 1000 soles. Si se inscribe Mark Zuckerberg, el promedio parecerá de millonarios. Su sueldo es un outlier.

### 💻 Práctica en Python (Seaborn / Pandas)
* **Visualización:** Usamos la librería `seaborn` para crear diagramas de cajas (boxplots) con `sns.boxplot(x=df['columna'])`.
* **Filtrado matemático:** Calculamos el Cuartil 1 (25%) y Cuartil 3 (75%) con Pandas, sacamos el Rango Intercuartílico (IQR) y filtramos usando operadores lógicos para mantener solo los valores dentro del límite aceptable.

---

## 4. Escala de los Datos
Si las variables manejan rangos muy diferentes (ej. edad de 1-100 vs. consumo de megabytes de 0-40960), los algoritmos pueden darle más peso erróneamente al número más grande. Para evitarlo, escalamos los datos:

| Método | ¿Qué hace? | ¿Cuándo usarlo? | Efecto |
| :--- | :--- | :--- | :--- |
| **Normalización (Min-Max)** | Comprime los datos a un rango exacto (normalmente entre 0 y 1). | Cuando los datos no siguen una distribución normal. | Altera la distribución original de los datos. |
| **Estandarización (Z-score)** | Centra los datos para que la media sea 0 y la desviación estándar sea 1. | Cuando los datos ya tienen forma de "campana" (Distribución Normal). | Mantiene la distribución original. |

### 💻 Práctica en Python (Scikit-Learn)
* **Normalizar:** Instancias `MinMaxScaler()`.
* **Estandarizar:** Instancias `StandardScaler()`.
* **Aplicación:** Pasas tus datos por la función `.fit_transform()` del objeto instanciado.

---

## 5. Transformación de Variables Nominales (Encoding)
Los modelos de Machine Learning son fórmulas matemáticas; no entienden texto, solo números. Las columnas de texto deben traducirse:

1. **Label Encoding:** Asigna un número a cada categoría (ej. Azul=1, Verde=2, Rojo=3). 
   * *Problema:* El modelo puede asumir jerarquía (Rojo vale más que Azul porque 3 > 1). Usar solo si hay un orden real (ej. Bajo, Medio, Alto).
2. **One-Hot Encoding:** Crea una columna nueva por categoría con valores booleanos (1 si pertenece, 0 si no).
   * *Problema:* Si hay demasiadas categorías únicas, crea un exceso de columnas (maldición de la dimensionalidad).

> **💡 Ejemplo: Variable "Color de Auto" (Rojo, Azul, Verde)**
> * *Label Encoding:* Una sola columna con números (1, 2, 3).
> * *One-Hot Encoding:* Se crean tres columnas (`Es_Rojo`, `Es_Azul`, `Es_Verde`). Si es azul: `Es_Azul` = 1, el resto = 0.

### 💻 Práctica en Python (Pandas / Scikit-Learn)
* **Label Encoding:** Usamos `LabelEncoder()` de `scikit-learn` para transformar categorías en números enteros.
* **One-Hot Encoding:** La forma más rápida es la función nativa `pd.get_dummies(df)`, que detecta el texto, borra la columna original y genera las nuevas columnas binarias automáticamente.

---

# Unidad 3: Algoritmos Predictivos y Regresión

Si en la unidad anterior preparamos los datos, en esta unidad comenzamos a construir el "cerebro" matemático que aprenderá de ellos. Aquí tienes el resumen estructurado de la clase sobre **Regresión**.

---

## 1. ¿Qué es la Regresión?

Recordando nuestro mapa de Machine Learning, la regresión es una técnica de aprendizaje supervisado. La característica principal que la define es que **la variable objetivo (lo que queremos predecir) es de tipo numérico continuo**.



[Image of Linear regression data points and best fit line]


El marco general asume que existe una relación matemática representada como: 
$$Y = f(X) + \epsilon$$

En esta ecuación:
* $Y$ es la respuesta cuantitativa o variable objetivo.
* $X$ representa los predictores, variables o características.
* $f$ es la información sistemática que $X$ proporciona sobre $Y$.
* $\epsilon$ es el término de error aleatorio.

En el desarrollo de software tradicional, nosotros escribimos la función `f(X)`. En Machine Learning, el objetivo es **estimar $f$** basándonos en los datos históricos, ya sea para hacer **predicciones** sobre datos nuevos o **inferencia** para entender cómo las variables se relacionan entre sí.

> 💡 **Ejemplo súper claro:** Imagina que quieres predecir el tiempo de carga de un servidor web ($Y$). Tus predictores ($X$) podrían ser la cantidad de usuarios activos, la memoria RAM disponible y el ancho de banda. La regresión buscará la función matemática que mejor conecte esos recursos con el tiempo de carga final.

---

## 2. ¿Cómo estimamos esa función?

Existen dos grandes enfoques:

* **Métodos Paramétricos:** Asumen una forma específica para la función $f$ (por ejemplo, asumen que la relación es una línea recta) y luego el algoritmo solo debe calcular los parámetros o coeficientes de esa forma.
* **Métodos No Paramétricos:** No asumen ninguna forma funcional explícita sobre $f$, lo que les da mucha flexibilidad, pero requieren una cantidad masiva de datos para estimar la función correctamente.

---

## 3. Regresión Lineal (Simple y Múltiple)

Es el método paramétrico más clásico.

* **Regresión Lineal Simple:** Predice el objetivo basándose en un único predictor. Su ecuación es la clásica recta: 
  $$Y \approx \beta_0 + \beta_1X$$
* **Regresión Lineal Múltiple:** Utiliza múltiples predictores para estimar el objetivo. Su ecuación se expande a: 
  $$Y = \beta_0 + \beta_1X_1 + \beta_2X_2 + ... + \beta_pX_p + \epsilon$$

---

## 4. ¿Cómo aprende la máquina? (El Descenso de la Gradiente)

Para que la máquina sepa si su recta está haciendo buenas predicciones, usa una **Función de Costo**, que cuantifica el error entre el valor real y el valor predicho por el modelo.

Para encontrar los mejores parámetros (los que generan el menor error), se utiliza un algoritmo de optimización llamado **Descenso de la Gradiente**.



> 💡 **Ejemplo súper claro:** Imagina que estás en la cima de una montaña con los ojos vendados y quieres llegar al valle más bajo (el mínimo error). El Descenso de la Gradiente es como dar pequeños pasos sintiendo la inclinación del suelo con tus pies; siempre te mueves en la dirección donde la pendiente baja, hasta que llegas a una zona plana donde ya no puedes bajar más.

---

## 5. El gran reto: Overfitting vs. Underfitting

Al entrenar modelos, buscamos un equilibrio (Trade-off) entre el sesgo (Bias) y la varianza (Variance).



* **Underfitting (Alto Sesgo):** El modelo es demasiado simple y no logra capturar los patrones subyacentes de los datos.
* **Overfitting (Alta Varianza):** El modelo es demasiado complejo; "memoriza" el ruido de los datos de entrenamiento, pero fracasa terriblemente cuando le pasamos datos nuevos en producción.

---

## 6. Métricas de Evaluación

Para medir qué tan bien rinde nuestro modelo de regresión, no usamos "porcentaje de aciertos" (porque predecimos números exactos infinitos). Usamos métricas de error:

* **MAE:** Error absoluto medio.
* **MSE:** Error cuadrático medio.
* **RMSE:** Raíz del error cuadrático medio.
* **$R^2$:** Coeficiente de determinación, que indica la proporción de la varianza en $Y$ que es explicada por nuestro modelo.

---
---

# Taller Práctico: Implementación con Scikit-Learn

En el mundo del software, la teoría matemática puede sonar abstracta, pero cuando la vemos traducida a líneas de código, todo cobra mucho más sentido. En este taller construimos nuestra primera máquina predictiva usando la librería `scikit-learn`. 

Aquí tienes el paralelismo exacto entre la teoría y el código:

### 1. Definir $X$ y $Y$ (La Ecuación Fundamental)
* **Teoría:** La regresión busca resolver $Y = f(X) + \epsilon$. $Y$ es lo que predecimos (Target) y $X$ los datos que usamos (Features).
* **Práctica (Pandas):** Separar el DataFrame en dos partes. Una variable `X` (columnas predictoras) y una variable `y` (columna objetivo).

### 2. El antídoto contra el Overfitting: Train/Test Split
* **Teoría:** Para evitar el *Overfitting*, nunca evaluamos al modelo con los mismos datos que usó para aprender.
* **Práctica (Scikit-Learn):** Utilizamos `train_test_split(X, y)` para cortar los datos:
  * **~80% Entrenamiento** (`X_train`, `y_train`): El material de estudio.
  * **~20% Prueba** (`X_test`, `y_test`): El "examen final" oculto.

### 3. Asumir la forma matemática (Método Paramétrico)
* **Teoría:** Usamos Regresión Lineal (método paramétrico que asume una relación lineal).
* **Práctica:** Instanciamos el modelo para definir la "arquitectura" matemática:
  ```python
  modelo = LinearRegression()
  ```
---
# 🧠 Unidad 4: Clasificación y Regresión Logística

Esta clase marca un hito importantísimo: damos el salto de predecir números infinitos a tomar **decisiones concretas**. Aquí tienes el resumen estructurado de los conceptos clave, aterrizados a situaciones del mundo real y su aplicación en código.

---

## 📚 PARTE 1: Teoría y Conceptos Clave

### 1. Clasificación vs. Regresión: ¿Cuál es la diferencia?
Mientras que en la Unidad 3 (Regresión) predecíamos variables continuas (como el precio de una casa), la **Clasificación predice variables discretas o etiquetas**.

El caso más común es la **Clasificación Binaria**, donde la variable objetivo $y$ solo puede ser `0` o `1`. Por convención, la "Clase Positiva" (`1`) suele ser el evento de interés que estamos buscando.

> 💡 **Ejemplo:** Predecir cuántos megabytes de logs se extraerán hoy es una *regresión*. Predecir si una extracción de logs es una "Anomalía de Seguridad" (`1`) o "Tráfico Normal" (`0`) es *clasificación binaria*.

### 2. K-Vecinos Cercanos (KNN)
Es un método intuitivo basado en la premisa: *"Dime con quién andas y te diré quién eres"*. 
Para clasificar una observación nueva, el algoritmo busca los $K$ puntos más cercanos (usando la distancia Euclidiana) y hace una "votación".

> 💡 **Ejemplo:** Quieres predecir si un cliente se inscribirá al plan "Black" del gimnasio. Si miras a sus 5 vecinos más cercanos (personas con rutinas similares) y 4 tienen el plan Black, el modelo lo clasifica como "Plan Black".

### 3. ¿Por qué NO usar Regresión Lineal para Clasificar?
Si queremos separar dos clases (`0` y `1`), trazar una línea recta clásica trae dos problemas graves:
1. Puede darnos valores gigantes (2500) o negativos (-40), lo cual no tiene sentido si buscamos probabilidades entre 0 y 1.
2. Es extremadamente sensible a datos atípicos (*outliers*), lo que arruinaría nuestro umbral de decisión.

### 4. La Solución: Regresión Logística y la Función Sigmoide
Tomamos la línea recta y la pasamos por un "embudo" matemático llamado **Función Logística** o **Sigmoide**:

$$g(x) = \frac{1}{1 + e^{-x}}$$

Esta función aplasta cualquier número y lo convierte en un valor estrictamente entre **0 y 1**. 
La salida $h(x)$ se interpreta como la **probabilidad** de que el evento sea positivo. 
* Si la probabilidad es $\ge 0.5 \rightarrow$ predecimos `1`. 
* Si es $< 0.5 \rightarrow$ predecimos `0`.

### 5. La Función de Costo (¿Cómo aprende?)
La Regresión Logística usa una función de costo logarítmica (Log-Loss) que **penaliza brutalmente los errores de confianza**. Si el modelo está 99.9% seguro de que una transacción es legítima, pero resulta ser fraude, el costo matemático se dispara al infinito, obligando al algoritmo a ajustar sus parámetros usando el *Descenso de la Gradiente*.

### 6. Midiendo el Éxito: La Matriz de Confusión
En clasificación, la métrica de *Accuracy* (Exactitud) puede ser engañosa si los datos están desbalanceados. Necesitamos desglosar los Verdaderos/Falsos Positivos y Negativos para calcular:
* **Precisión:** Minimizar Falsos Positivos.
* **Recall (Sensibilidad):** Minimizar Falsos Negativos.

```json?chameleon
{"component":"LlmGeneratedComponent","props":{"height":"600px","prompt":"Objetivo: Una calculadora interactiva de Matriz de Confusión para visualizar métricas de evaluación. Estado de los Datos: valores iniciales TP=80, TN=900, FP=20, FN=10. Estrategia: Form Layout (Calculadora). Entradas: Cuatro campos numéricos o deslizadores para Verdaderos Positivos (TP), Verdaderos Negativos (TN), Falsos Positivos (FP) y Falsos Negativos (FN). Comportamiento: Calcular y mostrar dinámicamente los resultados de Exactitud (Accuracy), Precisión (Precision), Sensibilidad (Recall) y F1-score a medida que el usuario ajusta las entradas. Resaltar visualmente cómo cambian los valores e incluir las fórmulas subyacentes para que el usuario aprenda la relación matemática.","id":"im_61a4e7e25e1d8aa7"}}
```

> ❓ **Reflexión de Estudio:** La relación entre Precisión y Recall es un *Trade-off*. Si estuvieras diseñando un modelo para un hospital que detecta una enfermedad grave, ¿preferirías optimizar para Alta Precisión o Alto Recall? ¿Por qué?

---

## 💻 PARTE 2: Implementación en Python (Pipeline de ML)

Cruce exacto entre la teoría y las celdas del **Jupyter Notebook** usando Pandas y Scikit-Learn:

### 1. El Problema y la Variable Objetivo (Target)
* **Teoría:** Predecir entre dos clases excluyentes, $y \in \{0, 1\}$.
* **Práctica:** Usamos un dataset médico para predecir ataques cardíacos (`HeartDisease`). 
  * `df['HeartDisease'].value_counts(normalize=True)` verifica el balance de clases. Al estar 50/50, podemos confiar en la métrica de *Accuracy*.

### 2. Preprocesamiento (Aplicando la Unidad 2)
* **One-Hot Encoding:** Convertimos texto a números con `pd.get_dummies(df_cat, drop_first=True)`. El `drop_first` evita redundancia matemática.
* **Estratificación:** `train_test_split(..., stratify=y)` asegura que el set de entrenamiento y prueba mantengan la proporción original 50/50.
* **Escalado:** `MinMaxScaler()` lleva valores dispares (edad, colesterol) a un rango entre 0 y 1.

### 3. Entrenando el Cerebro (Regresión Logística)
Toda la compleja matemática iterativa se ejecuta en dos líneas:
```python
from sklearn.linear_model import LogisticRegression

clf = LogisticRegression()
clf.fit(X_train, y_train) # El modelo converge y calcula sus "pesos"
```

### 4. La Función Sigmoide en Acción
* `clf.predict_proba(X_test)`: Devuelve las **probabilidades puras** (ej. "85% seguro de que es 1"). Es la salida directa de la Sigmoide.
* `y_score_test > 0.5`: Aplica manualmente la frontera de decisión.
* `clf.predict(X_test)`: Aplica automáticamente el umbral de 0.5 y devuelve `1` o `0`.

### 5. Medición del Desempeño
* **A mano:** `y_correctas / y_total`.
* **Profesional:** `accuracy_score(y_test, y_pred_test)`. 
* Comparamos arreglos de predicciones vs reales para encontrar visualmente los Falsos Positivos y Falsos Negativos.

---

# Unidad 5: Evaluación y Optimización de Modelos de Machine Learning

Esta unidad se centra en el "arte" de tomar buenas decisiones al crear modelos: cómo saber si hemos creado el *mejor* modelo posible y cómo asegurarnos de que no nos está engañando.

---

## 1. Evaluando y Comparando Modelos (Los Splits)

Para comparar varios modelos y elegir el mejor, es fundamental dividir los datos en tres grupos distintos:

* **Entrenamiento (Train):** Los datos que usamos para que los modelos aprendan los patrones.
* **Validación (Validation):** El "simulacro de examen". Se usa para comparar el rendimiento de los distintos modelos y ajustar sus configuraciones.
* **Prueba (Test):** El examen final absoluto. Se usa **una sola vez** al final del proyecto para reportar cómo le irá al modelo en el mundo real.

### Validación Cruzada (K-Fold Cross-Validation)
Cuando tenemos muy pocos datos y no podemos separarlos en tres grupos fijos, utilizamos la Validación Cruzada:
1. Dividimos el set de entrenamiento en $K$ partes (ej. 5 partes).
2. Entrenamos con $K-1$ partes y validamos con la 1 restante.
3. Repetimos el proceso $K$ veces rotando la parte de validación.
4. Promediamos el resultado final.

> **Ejemplo:** Imagina que te preparas para una maratón. Tu rutina diaria es el *Train*. Los domingos corres simulacros de 10km con distintas zapatillas para ver cuáles son mejores; eso es la *Validación*. El día de la carrera oficial, que solo ocurre una vez, es el *Test*.

---

## 2. Parámetros vs. Hiperparámetros

* **Parámetros:** Los descubre y ajusta la máquina por sí sola durante el entrenamiento (ej. los pesos $\theta$ de la ecuación de regresión).
* **Hiperparámetros:** Los configura el Científico de Datos *antes* del entrenamiento (ej. la tasa de aprendizaje $\alpha$, o el número $K$ en K-Vecinos).

**Búsqueda en Grilla (Grid Search):**
Técnica para encontrar los mejores hiperparámetros. Se programa a la computadora para que pruebe automáticamente múltiples combinaciones mediante prueba y error hasta encontrar la configuración óptima.

> **Ejemplo:** Al hornear un pastel, las reacciones químicas en el horno son los **parámetros** (ocurren solas). La temperatura y el tiempo en el cronómetro son los **hiperparámetros** (los configuras tú).

---

## 3. El Problema del Ajuste: Underfitting vs. Overfitting

Este es el concepto más crítico en Machine Learning a la hora de evaluar el rendimiento.

* **Sub-ajuste (Underfitting):** El modelo es demasiado simple. No captura la tendencia de los datos y falla tanto en entrenamiento como en pruebas. (Ej. Un estudiante que no estudió nada).
* **Ajuste Ideal (Fit):** El modelo captura la tendencia general sin obsesionarse con el ruido aleatorio de los datos.
* **Sobreajuste (Overfitting):** El modelo es demasiado complejo. Memoriza los datos de entrenamiento (incluyendo el ruido), pero fracasa rotundamente ante datos nuevos. (Ej. Un estudiante que memorizó las respuestas exactas pero reprueba si le cambian una coma).

> **Nota visual:** A medida que aumenta la complejidad del modelo, el *Error de Entrenamiento* siempre baja. Sin embargo, el *Error de Validación* baja al principio y luego se dispara drásticamente cuando comienza el Overfitting.

---

## 4. La Solución al Overfitting: Regularización

Si un modelo sufre de sobreajuste, aplicamos **Regularización**. 

Matemáticamente, consiste en agregar un término de penalización (constante $\lambda$) a la función de costo $J(x)$. Esto obliga al algoritmo (como el Descenso de la Gradiente) a "encoger" los coeficientes $\theta$, acercándolos a cero. 
* **Efecto:** Suaviza la curva de predicción y evita que el modelo sea hipersensible al ruido.

> **Ejemplo:** Un escritor novato que usa palabras muy rebuscadas para impresionar es un modelo con *overfitting*. La Regularización actúa como un editor estricto que lo penaliza por cada palabra compleja, obligándolo a escribir de forma más simple y general.

---

## 5. Clasificación Multiclase y Métricas

Para predecir entre más de dos categorías (ej. Perro, Gato o Loro), usamos la estrategia **One-vs-All (Uno contra Todos)**. Se entrenan modelos binarios separados:
1. ¿Es Gato o No? -> Probabilidad
2. ¿Es Perro o No? -> Probabilidad
3. ¿Es Loro o No? -> Probabilidad
*El modelo selecciona la clase con la probabilidad más alta.*

**Métricas:** Se calcula la Precisión, Sensibilidad (Recall) y F1-Score para *cada clase por separado* (considerándola como la Positiva y el resto como Negativa) y luego se promedia.

---
---

# Taller Práctico: Pipeline Profesional End-to-End

Aplicación de los conceptos teóricos a un entorno de producción real, resolviendo un problema clásico: la predicción de fuga de clientes (Churn).

## A. Prevención de Fugas de Datos (Data Leakage)
Al hacer la triple división (Train / Val / Test), es crítico aplicar transformaciones (como la normalización de datos) de forma segura.
* **Regla de oro:** El escalador (ej. `MinMaxScaler`) **solo** se ajusta (`fit`) con los datos de entrenamiento. Luego, solo transforma (`transform`) a Validación y Prueba. 
* Hacer un `fit` en Validación o Prueba es hacer trampa, ya que el modelo "espiaría" la distribución del examen antes de darlo.

## B. Cross-Validation con Pipelines
Para evitar hacer bucles manuales y prevenir cruces de información:
* Utilizamos herramientas como `cross_val_score`.
* Implementamos un `Pipeline` (ej. en Scikit-Learn). Esto garantiza que, en cada rotación del K-Fold, pasos como el escalado se calculen *exclusivamente* en la porción de entrenamiento de ese turno específico.

## C. Optimización con Grid Search
* Se define un `param_grid` (un diccionario con las opciones a probar, ej. distintas profundidades para un Árbol de Decisión).
* Se pasa a `GridSearchCV`, que prueba todas las combinaciones con validación cruzada y devuelve la configuración ganadora (`best_params_`).

## D. Diagnóstico Visual con Curvas de Aprendizaje
Sirven para detectar el Overfitting visualmente:
* Si la curva de entrenamiento tiene un rendimiento perfecto (cerca de 1.0) pero la de validación está muy por debajo, esa gran **brecha** indica Overfitting.
* **Solución:** Reducir la complejidad (ej. limitar la profundidad del árbol). Al hacerlo, la brecha se cierra, las curvas convergen y logramos un Ajuste Ideal.

## E. Despliegue (Exportación del Modelo)
Una vez validado el modelo, se re-entrena con toda la data de desarrollo junta (`trainval`) y se evalúa en `Test`.
* **Empaquetado:** Se utiliza la librería `pickle` para exportar el modelo matemático y el escalador a archivos físicos. Esto permite levantarlos posteriormente como un microservicio o API.

## F. Valor de Negocio: La Curva Lift
Métrica clave para convencer al negocio. Agrupa a las predicciones en quintiles y demuestra la efectividad del modelo frente al azar. 
* **Ejemplo:** "Si contactamos al 20% de clientes que el modelo marca con mayor riesgo, evitaremos el doble de fugas que si elegimos clientes al azar".

----

# Unidad 6: Árboles de Decisión

Esta **Unidad 6** es fascinante porque los Árboles de Decisión son uno de los algoritmos más intuitivos que existen; de hecho, ¡los humanos tomamos decisiones así todo el tiempo!

Aquí tienes el resumen estructurado de la clase, con ejemplos claros para dominar el tema:

---

## 1. ¿Qué es un Árbol de Decisión? (La Intuición)

Un árbol de decisión es un algoritmo que funciona exactamente igual al clásico juego de mesa **"Adivina Quién" (Guess Who?)**. Comienzas con un conjunto grande de datos y vas haciendo una secuencia de preguntas clave para ir descartando opciones hasta llegar a una respuesta final.

* **Nodo Raíz:** La primera pregunta (la más importante, en la cima del árbol).
* **Nodos de Decisión:** Las preguntas intermedias (donde el árbol se divide).
* **Nodos Hoja:** La decisión o predicción final (Ej. "Aceptar crédito" o "Rechazar crédito").

> 💡 **Ejemplo súper claro:** Imagina que tienes que adivinar un personaje. Si preguntas *"¿Usa lentes?"* y te responden *"Sí"*, acabas de dividir (particionar) tu base de datos y descartar a la mitad de los personajes. El algoritmo hace exactamente esto, buscando siempre la pregunta que descarte más opciones de un solo golpe.

---

## 2. ¿Cómo elige la máquina qué preguntar primero?

La máquina no adivina las preguntas al azar; usa matemáticas para medir la **"Impureza"** de los datos. Su objetivo es buscar la pregunta que separe los datos en grupos lo más puros (homogéneos) posibles. 

Existen dos algoritmos principales para esto:

* **Algoritmo ID3 (Usa Entropía y Ganancia de Información):** * La **Entropía** mide el nivel de caos o desorden en los datos. 
  * La máquina calcula cuánta **Ganancia de Información** obtiene al hacer una pregunta (es decir, cuánto se reduce el caos). 
  * La pregunta que reduzca más el caos se convierte en el Nodo Raíz. 
  * *Ojo: ID3 funciona mejor con variables de texto/categorías.*

* **Algoritmo CART (Usa Índice de Impureza de Gini):** * Es una versión más moderna y eficiente. 
  * Genera árboles estrictamente binarios (preguntas de Sí/No).
  * Usa el **Índice de Gini** para medir la impureza (`0` es un grupo perfectamente puro, `1` es caos total). 
  * *Ojo: CART requiere que todas las variables sean numéricas.*

> 💡 **Ejemplo súper claro:** Imagina una caja con 50 canicas rojas y 50 azules (Caos total = Índice Gini alto). El modelo se pregunta: *"¿Si divido las canicas por tamaño, se separan los colores?"*. Si al separar por "Canicas Grandes vs Pequeñas" terminas con una caja de 49 rojas y 1 azul (Casi pura = Índice Gini bajo), el algoritmo dice: *"¡Excelente! 'Tamaño' es mi primera gran pregunta"*.

---

## 3. Árboles de Regresión (CART)

Aunque solemos usar los árboles para clasificar (Sí/No, Perro/Gato), el algoritmo CART también sirve para **Regresión** (predecir números continuos, como el precio de una casa). 

* En lugar de que el Nodo Hoja tenga una etiqueta categórica, el Nodo Hoja calcula el **promedio (media)** de todos los registros que cayeron en esa hoja. 
* En vez de usar Gini o Entropía, usa el **Error Cuadrático Medio (MSE)** para decidir cómo separar mejor los datos.

---

## 4. El Talón de Aquiles: Sobreajuste (Overfitting) y Poda

Los árboles de decisión son notoriamente propensos al **Sobreajuste**. Si los dejas crecer sin control, seguirán haciendo preguntas hasta que cada Nodo Hoja tenga un solo elemento. El árbol "memorizará" tu base de datos de entrenamiento a la perfección, pero fallará miserablemente con datos nuevos en el mundo real.

Para evitar este problema, aplicamos técnicas de **Poda (Pruning)**:

* **Pre-poda:** Le decimos al algoritmo desde el inicio: *"Solo puedes hacer un máximo de 5 preguntas de profundidad"* (Limitamos el hiperparámetro `max_depth`). Esto detiene el crecimiento temprano.
* **Post-poda:** Dejamos que el árbol crezca inmensamente y luego, retrocediendo, vamos cortando las ramas más débiles que no aportan valor real al modelo.