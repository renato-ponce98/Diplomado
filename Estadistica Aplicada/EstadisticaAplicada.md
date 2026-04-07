# 📊 Guía de Estudio: Exploración y Comprensión de Datos

## 1. ¿Qué es la Estadística realmente?
Más allá de los números complejos, la estadística es el arte de darle sentido a los datos para resolver problemas del mundo real. Su superpoder principal es ayudarnos a tomar decisiones trabajando con la incertidumbre.

> **💡 Ejemplo de la vida real:** Imagina las apuestas deportivas. Si quieres saber qué equipo ganará un partido, la estadística analiza el histórico de goles y resultados previos para calcular probabilidades y reducir la incertidumbre.

---

## 2. El Corazón de los Datos: Tipos de Variables
Una variable es una característica que estamos midiendo, y sus valores cambian o varían entre un sujeto y otro. Para analizarlas, primero debemos clasificarlas en dos grandes grupos:

### A. Variables Cualitativas (o Categóricas)
Representan cualidades, atributos o grupos. No se pueden sumar ni restar. Pueden tener un orden jerárquico (Ordinales) o no tenerlo (Nominales).
* **Ejemplo:** Evaluar la "Calidad de Servicio" de un restaurante. Las respuestas solo pueden caer en categorías: *Malo (0), Regular (1), Bueno (2) o Excelente (3)*.

### B. Variables Cuantitativas (Numéricas)
Son números reales con los que sí podemos hacer operaciones matemáticas. Se dividen en:
* **Discretas:** Números enteros o conteos. 
  * *Ejemplo:* La cantidad de asistentes a un evento (50, 150, 200 personas). ¡No puedes tener 1.5 personas!
* **Continuas:** Números con decimales o mediciones exactas.
  * *Ejemplo:* El peso exacto de un recién nacido (2.800 kg, 3.200 kg).

---

## 3. Análisis Descriptivo: Resumiendo la Historia
Cuando tienes miles de datos, necesitas resumirlos para entenderlos usando dos tipos de medidas:

### A. Medidas de Centralidad (¿Dónde está el medio?)
Buscan el punto de equilibrio de los datos.
* **Media:** El promedio clásico de todos los valores.
* **Mediana:** El valor que corta los datos ordenados exactamente a la mitad (el 50%).
* **Moda:** El valor que más se repite en el conjunto.

> **⚠️ ¿Por qué usar las tres?** En una empresa, 9 empleados ganan 1,000 soles y el jefe gana 20,000 soles. La *moda* y la *mediana* serán 1,000 (la realidad de la mayoría), pero la *media* saldrá muy alta y sesgada por el sueldo del jefe. 

### B. Medidas de Dispersión (¿Qué tan esparcidos están?)
Miden si los datos están muy agrupados o muy alejados del centro. Incluyen métricas como el Mínimo, Máximo, Rango, Varianza y Desviación Típica.

> **💡 Ejemplo visual:** Dos salones tienen un promedio de notas de 14. En el Salón A, todos sacaron exactamente 14 (dispersión cero). En el Salón B, la mitad sacó 0 y la otra mitad sacó 20 (dispersión muy alta). El promedio es el mismo, pero el comportamiento de los datos es completamente distinto.

---

## 4. Visualización de Datos
El último paso de la exploración es mostrar los datos gráficamente, utilizando herramientas de Python como **Matplotlib** y **Seaborn**.

* **Variables Cuantitativas:** Gráficos de dispersión, líneas, histogramas o diagramas de cajas y bigotes (Boxplots).
* **Variables Cualitativas:** Gráficos de barras o de pastel (Pie charts).

> **🛑 Ojo del Profesor - Errores de Construcción:** ¡Un mal gráfico miente! Por ejemplo, un gráfico de pastel donde los porcentajes suman más del 100% (70% + 63% + 60%) es un error fatal de diseño.

---

## 5. El Flujo de Trabajo: Teoría vs. Práctica en Python

Al trabajar en entornos como Google Colab o Jupyter, la teoría se traduce en las siguientes acciones:

| Concepto Teórico | Aplicación Práctica en Python (Pandas / Matplotlib) |
| :--- | :--- |
| **Conjunto de Datos** | Uso de `pandas` para cargar la base de datos (archivo `.csv`) en una tabla interactiva llamada *DataFrame*. |
| **Tipos de Variables** | Inspección de columnas usando `.info()` para separar variables cuantitativas (`int64`, `float64`) de cualitativas (`object`). |
| **Análisis Descriptivo** | Uso rápido de `.describe()` para calcular media, desviación estándar, mínimo, máximo y cuartiles en milisegundos. |
| **Visualización** | Uso de `matplotlib` o `seaborn` para trazar gráficos de dispersión (continuas) o gráficos de barras (categóricas). |

### Resumen del Flujo del Analista:
1. **Fase de Exploración:** Importar el `.csv`, revisar filas/columnas, identificar datos faltantes y tipos de variables.
2. **Fase de Acción:** Calcular centralidad/dispersión y dibujar Boxplots o histogramas para entender el comportamiento real de los datos.

---

# 📊 Clase 2: Asociación entre Variables

### 1. El Concepto Central: ¿Qué es la Asociación?
En la estadística descriptiva inicial vemos las variables por separado. En la asociación, la pregunta clave es: **¿Si una variable cambia, la otra también lo hace?** Buscamos descubrir si existe un patrón o una relación de dependencia entre dos variables.

---

### 2. Cuantitativa vs. Cuantitativa (El mundo de la Correlación)
Cuando tienes dos variables numéricas y quieres saber si se mueven juntas, usamos el concepto de **Correlación** y el **Gráfico de Dispersión** (*Scatter plot*).

La correlación nos dice dos cosas fundamentales:
* **La dirección:** ¿Es positiva (si una sube, la otra sube) o negativa (si una sube, la otra baja)?
* **La fuerza:** ¿Qué tan pegados están los datos a esa tendencia? Se mide con un número entre `-1` y `1` (donde `0` significa que no hay relación alguna).

**Ejemplos prácticos:**
* 📈 **Correlación Positiva:** La temperatura del día y la venta de helados. A más calor, más helados vendidos. Se mueven en la misma dirección.
* 📉 **Correlación Negativa:** Horas viendo series en Netflix vs. calificación de tu examen al día siguiente. A más horas de series, menor calificación. Van en direcciones opuestas.

---

### 3. Cualitativa vs. Cualitativa (El mundo de las Categorías)
Cuando quieres ver si dos variables categóricas (grupos o etiquetas) están relacionadas, usamos **Tablas de Contingencia** (tablas cruzadas) y pruebas como el **Chi-cuadrado**.

Aquí no buscamos si "suben o bajan", sino si pertenecer a un grupo hace más probable que pertenezcas a otro.

* **Ejemplo práctico:** Analizar la asociación entre "Hacer deporte" (Sí/No) y "Tener problemas cardíacos" (Sí/No). Cruzamos los datos; si descubrimos que el 90% de los que tienen problemas cardíacos están en el grupo que "No hace deporte", se confirma una fuerte asociación entre ambas variables.

---

> ⚠️ **La Regla de Oro de la Estadística**
> ***"Correlación no implica causalidad."***
> Que dos variables se muevan juntas no significa que una cause la otra. 
> *Ejemplo:* En verano aumentan las ventas de helados y también los ataques de tiburones. ¡Están altamente correlacionadas! Pero comer helado no hace que te ataque un tiburón; ambas son causadas por una tercera variable externa: **el calor** (que lleva a la gente a comprar helados y a bañarse al mar).

---

## 💻 Paralelismo: Teoría vs. Práctica en Python

En la práctica, el objetivo es **buscar historias** entre las variables. Cruzamos columnas para responder preguntas de negocio o investigación (ej. ¿las variables numéricas más importantes suben al mismo tiempo? ¿un tipo de cliente compra más un tipo de producto?).

| Concepto Teórico | Aplicación Práctica en Python (Pandas / Seaborn) |
| :--- | :--- |
| **Correlación Numérica** <br>*(Cuantitativa vs. Cuantitativa)* | Uso de la función `.corr()` en un DataFrame para generar una matriz de números entre -1 y 1. Mide matemáticamente la fuerza de la relación lineal. |
| **Visualización de Correlación** | Mapas de calor con `sns.heatmap()` (colores intensos = alta correlación). <br> Gráficos de dispersión con `sns.scatterplot()` para ver la tendencia de los puntos. |
| **Tablas de Contingencia** <br>*(Cualitativa vs. Cualitativa)* | Uso de `pd.crosstab()` para cruzar columnas categóricas. Literalmente cuenta cuántas veces coinciden dos atributos. |
| **Comparación de Grupos** <br>*(Cualitativa vs. Cuantitativa)* | Gráficos de cajas agrupados usando `sns.boxplot(x='Categoría', y='Valor')`. Permite ver si el promedio o la dispersión cambian dependiendo del grupo. |

---

# Clase 3: Probabilidades
**El puente fundamental entre "describir" los datos y "predecir" el futuro.**

---

## 1. ¿Qué es la Probabilidad en el mundo real?
En estadística aplicada, la probabilidad es el lenguaje matemático que usamos para medir la **incertidumbre**. Nos permite cuantificar qué tan posible es que ocurra un evento, asignándole un valor entre 0 (imposible) y 1 (seguro), o del **0% al 100%**.

> 💡 **Ejemplo Clave:** > Imagina que trabajas en un banco. No puedes saber con 100% de seguridad si un cliente va a pagar su tarjeta de crédito el próximo mes. Pero usando su historial, la estadística te permite decir: *"Hay un 85% de probabilidad de que este cliente pague a tiempo"*. ¡Con ese número ya puedes tomar decisiones de negocio!

---

## 2. El Vocabulario Básico
Antes de hacer cálculos, necesitamos entender tres conceptos fundamentales:

* **Experimento:** Es la acción que genera un resultado (ej. lanzar un dado, o enviarle una promoción a un cliente).
* **Espacio Muestral:** Es la lista de *absolutamente todos* los resultados posibles (ej. en un dado tradicional es {1, 2, 3, 4, 5, 6}).
* **Evento:** Es el resultado específico que nos interesa estudiar. 

> 💡 **Ejemplo en Negocios:** > * **Experimento:** Observar a un cliente que entra a la tienda. 
> * **Espacio muestral:** {Compra, No Compra}. 
> * **Evento de interés:** Que el cliente {Compra}.

---

## 3. Los Tres Tipos de Probabilidad
Aquí es donde la estadística se vuelve una herramienta de análisis de datos real. Evaluamos los eventos de tres formas:

### A. Probabilidad Simple (o Marginal)
Es la probabilidad de que ocurra un solo evento, sin importar nada más.
* **Ejemplo:** La probabilidad de que cualquier cliente al azar compre un producto en tu web es del **10%**.

### B. Probabilidad Conjunta (La intersección "Y")
Es la probabilidad de que ocurran dos cosas *al mismo tiempo*. 
* **Ejemplo:** La probabilidad de que un cliente sea "Mujer" **Y** además compre "Zapatos de running". 

### C. Probabilidad Condicional (El "Dado que...")
¡El concepto más usado en Machine Learning y predicciones! Es la probabilidad de que ocurra un evento *sabiendo que ya ocurrió otro evento antes*. Se enfoca en cómo la información nueva cambia tus probabilidades. Matemáticamente se expresa como $P(A|B)$.
* **Ejemplo Clave:** La probabilidad de que un cliente compre un *case* para celular es bajita (5%). **Pero**, ¿cuál es la probabilidad de que compre el *case* **DADO QUE** acaba de comprar un iPhone 15? ¡La probabilidad se dispara al 80%! La condición previa cambia todo el panorama.

---

## 4. Distribuciones de Probabilidad (El molde de los datos)
En la vida real, los datos suelen seguir ciertos patrones o "moldes" predecibles llamados distribuciones.

* **Distribución Binomial:** Se usa cuando el resultado solo tiene dos opciones (Éxito/Fracaso, Sí/No).
    * *Aplicación:* Predecir si un correo es Spam o No es Spam.
* **Distribución Normal (La Campana de Gauss):** Se usa para datos continuos que se agrupan alrededor de un promedio, donde los valores extremos son raros.
    * *Aplicación:* La estatura de las personas, o las ventas diarias de un supermercado. La mayoría de los días venderás un promedio normal, y será muy raro tener un día con ventas de cero absoluto o un día con ventas multimillonarias.

![Campana de Gauss - Distribución Normal](Añade_Aqui_Tu_Imagen_De_La_Campana.png)

---

## 5. Paralelismo: Teoría vs. Práctica en Python

| Concepto Teórico | Aplicación Práctica en Python (Pandas / SciPy) |
| :--- | :--- |
| **Probabilidad Simple y Conjunta** | Uso de `pandas` para filtrar DataFrames y hacer divisiones básicas: `len(df[condicion]) / total`. |
| **Probabilidad Condicional** $P(A|B)$ | Uso de `pandas.crosstab()` cruzando dos variables con el parámetro `normalize='index'` o `normalize='columns'` para convertir conteos en porcentajes basados en una condición. |
| **Distribuciones de Probabilidad** | Uso de `scipy.stats` (ej. `scipy.stats.norm` o `scipy.stats.binom`) para calcular matemáticamente probabilidades exactas. |
| **Visualización de Incertidumbre** | Uso de `seaborn.histplot(kde=True)` para graficar datos y observar si forman visualmente la Campana de Gauss. |

---

## 6. El Flujo de Trabajo del Analista

* **Pasado vs. Futuro:** En análisis descriptivo (Clases 1 y 2), el código responde **"qué pasó"**. Con probabilidad (Clase 3), el código responde **"qué tan posible es que pase algo"**.
* **Ejemplo de Código Aplicado:** Calcular una probabilidad condicional en préstamos bancarios. En Python filtramos a los clientes independientes (Condición B) y de ese subgrupo calculamos el porcentaje que pagó a tiempo (Evento A). 

> **Nota Final:** Entender y programar estos conceptos es vital porque son el motor detrás de algoritmos de inteligencia artificial complejos, como los filtros antispam o los sistemas de recomendación de Netflix.

---

# Clase 4: Modelos de Probabilidad Discreta

## 1. ¿Qué significa "Discreta"?
Una variable **discreta** es aquella que se puede **contar** con números enteros (no hay puntos medios). Por ejemplo, puedes tener 0, 1, 2 o 3 quejas de clientes, pero no 2.5 quejas. Estos modelos nos ayudan a predecir conteos exactos.

---

## 2. El Ensayo de Bernoulli (La semilla de todo)
Es el modelo más básico que existe. Se usa cuando un experimento solo tiene **dos resultados posibles**: "Éxito" o "Fracaso". 
*Nota: En estadística, "Éxito" no significa que sea algo bueno, sino que ocurrió el evento específico que estamos buscando. La probabilidad de éxito se representa con $p$, y la de fracaso con $1-p$.*

> **Ejemplo de Negocio:** Lanzas una campaña de email marketing a un solo cliente. Solo hay dos opciones: el cliente abre el correo (Éxito, $p$) o lo ignora (Fracaso, $1-p$). 

---

## 3. La Distribución Binomial (Repitiendo la historia)
Sirve para predecir el número de "éxitos" en una cantidad fija de intentos ($n$), sabiendo que cada intento es independiente del otro. Es, en esencia, repetir el Ensayo de Bernoulli múltiples veces.

La fórmula matemática para calcular exactamente $k$ éxitos en $n$ intentos es:
$$P(X=k) = \binom{n}{k} p^k (1-p)^{n-k}$$

> **Ejemplo de Negocio:** Sabes por tu historial que el 20% de los clientes que entran a tu tienda terminan comprando algo ($p = 0.20$). Si hoy entran 10 personas a la tienda ($n = 10$), la distribución binomial te permite calcular la probabilidad de que *exactamente 3* de ellos compren ($k = 3$). 

---

## 4. La Distribución de Poisson (Carrera contra el reloj)
Mientras que la Binomial cuenta éxitos en una cantidad fija de *intentos*, **Poisson** cuenta la cantidad de veces que ocurre un evento en un **intervalo de tiempo o espacio continuo**. 
Aquí usamos una variable llamada $\lambda$ (Lambda), que representa el promedio histórico de ocurrencias.

> **Ejemplo de Negocio:** Eres el gerente de un call center y sabes que, en promedio, reciben 15 llamadas por hora ($\lambda = 15$). Usando el modelo de Poisson, puedes calcular cuál es la probabilidad de que en la próxima hora recibas un "pico" de 25 llamadas para decidir si necesitas más personal.

---

## 5. La Distribución Hipergeométrica (El modelo sin reemplazo)
Se parece mucho a la Binomial, pero con una diferencia clave: **el tamaño de la población es pequeño y no hay reemplazo**. Si sacas un elemento, cambias las probabilidades para el siguiente intento.

> **Ejemplo de Negocio:** Tienes un lote de 20 laptops en un almacén, y sabes que 3 están defectuosas. Si tomas 5 laptops al azar para enviarlas a una tienda, la hipergeométrica te calcula la probabilidad de que te toque alguna defectuosa. Como la cantidad de laptops va bajando, las probabilidades cambian en cada paso.

---

### 📌 Resumen Rápido para el Mundo Real:
* **Bernoulli:** 1 intento, 2 resultados (Sí/No).
* **Binomial:** Varios intentos, contando los "Sí".
* **Poisson:** Contando eventos en un periodo de tiempo.
* **Hipergeométrica:** Sacar elementos de un grupo pequeño sin devolverlos.

---

## Paralelismo: Teoría vs. Práctica en Python (`scipy.stats`)

En Python, casi todo el modelado de probabilidades se realiza utilizando el submódulo `scipy.stats`.

| Concepto Teórico | Aplicación Práctica (`scipy.stats`) | Explicación de Parámetros |
| :--- | :--- | :--- |
| **Distribución Binomial** | `stats.binom(n, p)` | `n` = número de intentos, `p` = probabilidad de éxito. |
| **Distribución de Poisson** | `stats.poisson(mu)` | `mu` = tasa promedio (lo que en teoría llamamos $\lambda$). |
| **Dist. Hipergeométrica** | `stats.hypergeom(M, n, N)` | `M` = elementos totales, `n` = éxitos totales, `N` = extracciones. |

---

## El Gran Truco del Taller: PMF vs CDF

Entender la diferencia entre estas dos terminaciones al programar es el 80% del éxito al evaluar probabilidades:

### 1. Función de Masa de Probabilidad (PMF - *Probability Mass Function*)
* **¿Para qué sirve?** Para calcular la probabilidad de un número **EXACTO**.
* **Ejemplo en código:** `stats.binom.pmf(k=3, n=10, p=0.2)`
* **Traducción literal:** *"Calcula la probabilidad de que EXACTAMENTE 3 clientes compren, si entran 10 y la probabilidad de compra es del 20%"*.

### 2. Función de Distribución Acumulada (CDF - *Cumulative Distribution Function*)
* **¿Para qué sirve?** Para calcular la probabilidad de un número **O MENOS** (acumulado).
* **Ejemplo en código:** `stats.binom.cdf(k=3, n=10, p=0.2)`
* **Traducción literal:** *"Calcula la probabilidad de que compren 3 clientes, O 2, O 1, O NINGUNO"*. (Suma las probabilidades desde el 0 hasta el 3).

---

# Clase 5: Modelos de Probabilidad Continua

En esta etapa, la estadística se conecta verdaderamente con la naturaleza y el universo. Pasamos de contar cosas exactas (como hicimos con los modelos discretos) a **medir** el mundo real.

---

## 1. El cambio de chip: ¿Qué es una Variable Continua?

A diferencia de las variables discretas donde contamos números enteros (ej. 0, 1, 2 clientes), las variables continuas son aquellas que se **miden** y pueden tener infinitos valores decimales. 

> **🧠 El truco mental:** Si requiere un instrumento de medición (una balanza, un cronómetro, una cinta métrica), es continua. 
> 
> **💡 Ejemplo:** El tiempo exacto que tardas en llegar al trabajo no son "30 minutos". Si tuvieras un cronómetro perfecto, serían 30.15487... minutos. 

---

## 2. La Regla de Oro: ¡La probabilidad exacta es CERO!

En el mundo continuo, es imposible calcular la probabilidad de que un evento ocurra en un punto microscópicamente exacto. En lugar de preguntar *"¿Cuál es la probabilidad de pesar exactamente 70.00000 kg?"*, preguntamos *"¿Cuál es la probabilidad de pesar **entre** 69 kg y 71 kg?"*. 

**⚠️ Regla fundamental:** En estadística continua, siempre calculamos **áreas bajo una curva** (rangos o intervalos), no puntos exactos.

---

## 3. Los Tres Modelos Continuos Estrella

Estos son los "moldes" matemáticos principales que usamos para predecir variables de medición:

### A. La Distribución Uniforme *(El modelo del azar perfecto)*
Es el modelo más sencillo. Gráficamente es un rectángulo plano. Significa que todos los valores dentro de un rango tienen exactamente la misma probabilidad de ocurrir.
> **💡 Ejemplo:** Llegas a la parada del autobús y sabes que pasa exactamente cada 15 minutos, pero no sabes en qué minuto del ciclo estás. La probabilidad de que pase en el minuto 2 es idéntica a que pase en el minuto 14. 

### B. La Distribución Exponencial *(El modelo de las esperas)*
Este modelo tiene forma de resbaladera que cae rápidamente. Se usa para modelar **cuánto tiempo pasa** hasta que ocurre un evento.
> **💡 Ejemplo:** ¿Cuánto tiempo pasará hasta que una pieza de una máquina se rompa? Lo más probable es que falle pronto (probabilidad alta al principio), pero hay una pequeña probabilidad de que dure muchísimos años (la cola larga de la gráfica).

### C. La Distribución Normal *(La Campana de Gauss)*
El rey absoluto de la estadística. Tiene forma de campana perfectamente simétrica. Ocurre en casi todo lo que medimos en la naturaleza y en la sociedad: la mayoría de los datos se agrupan en el promedio, y los valores extremos son rarísimos.
Se define por dos parámetros:
* **Media ($\mu$):** El centro de la campana.
* **Desviación Estándar ($\sigma$):** Qué tan ancha o delgada es la campana.

> **💡 Ejemplo:** La estatura de los hombres adultos en un país. La gran mayoría medirá alrededor de 1.70m a 1.75m (el centro alto). Encontrar a alguien de 1.40m o 2.10m es sumamente raro (las colas bajitas).

---

## 4. La Estandarización (El superpoder de la Z)

¿Cómo comparas a un basquetbolista que anota 25 puntos por juego con un futbolista que anota 1 gol por juego? 

Para comparar datos distintos, se usa la **Puntuación Z** (estandarización). Esto convierte cualquier distribución normal a un formato estándar (donde el promedio es 0). Transforma los datos originales en un número que indica qué tan lejos (a cuántas desviaciones estándar) está ese valor del promedio general.

---

## 5. Paralelismo: Teoría vs. Práctica en Python

Aplicación del flujo de trabajo de un Científico de Datos en cuadernos Jupyter:

### Cuaderno 1: `01_Script_Distribuciones_continuas.ipynb`
* **La Teoría:** Calcular áreas bajo la curva para distribuciones continuas.
* **La Práctica:** Uso de `scipy.stats` (ej. `scipy.stats.norm`).
* **Concepto Clave en Código:** En el mundo continuo usamos **`.cdf()`** (Función de Distribución Acumulada) para calcular áreas, no probabilidades exactas.
    * *Ejemplo:* `stats.norm.cdf(x=75, loc=70, scale=2)` calcula el área (probabilidad) de pesar 75 kg o menos, con un promedio de 70 y desviación de 2.
    * *Nota:* La altura de la curva se dibuja con **`.pdf()`** (Función de Densidad), pero **la altura NO es la probabilidad, el área sí**.

### Cuaderno 2: `02_Script_Muestreo.ipynb`
* **La Teoría:** Al no poder medir a toda la población, tomamos "muestras" para estimar el total.
* **La Práctica:** Simulaciones usando `.rvs()` (Random Variates Sample) de `scipy` o `numpy.random` para generar miles de datos ficticios.
* **Valor de Negocio:** Permite simular escenarios (ej. *"Simula 10,000 clientes llegando con distribución Exponencial"*) para probar estrategias antes de lanzarlas al mundo real.

### Cuaderno 3: `03_mejor_distribucion.ipynb`
* **La Teoría:** En la vida real los datos son irregulares. Hay que descubrir qué molde matemático encaja mejor.
* **La Práctica:** Tomar un *dataset* real, graficar su histograma y usar Python para probarle diferentes "trajes" (curvas).
* **Herramientas:** Librerías como `fitter` o pruebas estadísticas como Kolmogorov-Smirnov (`kstest`) que devuelven un puntaje de similitud (ej. *"Tus datos se parecen en un 95% a una Distribución Normal"*).