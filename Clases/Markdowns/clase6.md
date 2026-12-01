# Clase 6: Derivadas Parciales y Plano Tangente

**Cálculo para Ciencia de Datos**
Capítulo 3. Derivadas y Optimización.
Eduardo Cerpa
Instituto de Ingeniería Matemática y Computacional
Facultad de Matemáticas
Pontificia Universidad Católica de Chile
2do semestre 2026

## Repaso de la clase anterior

En la clase anterior vimos que:

* Es relevante tener propiedades de estabilidad en nuestros algoritmos, es decir, que pequeñas perturbaciones en los datos *(Nota: "Is datos" en el original)* no impliquen grandes cambios en el resultado.

* Aparece el concepto de límite en varias variables.

* En varias variables hay que considerar infinitas trayectorias.

* Los límites son más delicados que en una variable.

* Dos trayectorias distintas pueden producir límites distintos.

* Verificar únicamente rectas puede ser insuficiente.

* La continuidad exige que el límite exista y coincida con el valor de la función.

* La continuidad permite asegurar en muchos casos la existencia de mínimos o máximos para funciones cuando están definidas en dominios compactos.

**Pregunta nueva:** Dado que el gráfico de $f:\mathbb{R}^{2}\rightarrow\mathbb{R}$ es una superficie, ¿cómo aproximar localmente esa superficie por un objeto más simple?

## Aproximación lineal en una variable

Sea $f:\mathbb{R}\rightarrow\mathbb{R}$ derivable en $x_{0}$. Cerca de $x_{0}$, la función puede aproximarse mediante una función lineal afín:

$$
L(x) = f(x_{0}) + f^{\prime}(x_{0})(x - x_{0}).
$$

La función $L$ satisface:

$$
L(x_{0}) = f(x_{0}) \quad \text{y} \quad L^{\prime}(x_{0}) = f^{\prime}(x_{0}).
$$

Por lo tanto, $L$ reproduce localmente:

* el valor de la función;

* su pendiente.

## ¿Cuál es el análogo en dos variables?

Consideramos ahora una función $f:\mathbb{R}^{2}\rightarrow\mathbb{R}$ y su gráfico $z=f(x,y)$ que es una superficie en $\mathbb{R}^{3}$. Nos preguntamos si existe una función lineal afín $z=L(x,y)$ cuyo gráfico se parezca al de $f$ cerca de un punto $(x_{0},y_{0})$.

El gráfico de $L$ será un plano que esperamos deba reproducir:

* la altura $f(x_{0},y_{0})$;

* la inclinación en dirección del eje $x$;

* la inclinación en dirección del eje $y$.

Para construir el plano necesitamos medir dos pendientes.

*(Nota sobre diapositiva 6)*: Se propone visualizar en GeoGebra el ejemplo $f(x,y) = x^{2} + y^{2}$ y $(x_{0},y_{0}) = (1,1)$.

## Derivadas parciales

### Primer corte: mantenemos $y=y_{0}$

Al fijar $y=y_{0}$, la superficie produce una curva de una variable:

$$
z = g(x) = f(x,y_{0}).
$$

Su pendiente en $x=x_{0}$ es $g^{\prime}(x_{0})$ e introducimos la definición de **derivada parcial con respecto a $x$** en el punto $(x_{0},y_{0})$ como:

$$
\frac{\partial f}{\partial x}(x_{0},y_{0}) = \lim_{h\rightarrow 0}\frac{f(x_{0}+h,y_{0})-f(x_{0},y_{0})}{h} = g^{\prime}(x_{0}).
$$

Esta cantidad mide el cambio local cuando solo modificamos $x$. También se usa la notación $f_{x}$ para la derivada parcial, por lo que usaremos:

$$
f_{x}(x_{0},y_{0}) = \frac{\partial f}{\partial x}(x_{0},y_{0}).
$$

### Segundo corte: mantenemos $x=x_{0}$

Al fijar $x=x_{0}$, la superficie produce una curva de una variable:

$$
z = h(y) = f(x_{0},y).
$$

Su pendiente en $y=y_{0}$ es $h^{\prime}(y_{0})$ e introducimos la definición de **derivada parcial con respecto a $y$** en el punto $(x_{0},y_{0})$ como:

$$
\frac{\partial f}{\partial y}(x_{0},y_{0}) = \lim_{k\rightarrow 0}\frac{f(x_{0},y_{0}+k)-f(x_{0},y_{0})}{k} = h^{\prime}(y_{0}).
$$

Esta cantidad mide el cambio local cuando solo modificamos $y$. También se usa la notación $f_{y}$ para la derivada parcial, por lo que usaremos:

$$
f_{y}(x_{0},y_{0}) = \frac{\partial f}{\partial y}(x_{0},y_{0}).
$$

## Plano tangente

### Dos vectores tangentes a la superficie

Dada la superficie definida por $z=f(x,y)$, nos paramos en el punto $(x_{0},y_{0},f(x_{0},y_{0}))$.

Los cortes $x=x_{0}$, $y=y_{0}$ y la definición de derivadas parciales nos permiten encontrar dos vectores tangentes a la superficie en el punto $(x_{0},y_{0},f(x_{0},y_{0}))$. Estos son:

$$
d_{1} = (1, 0, f_{x}(x_{0},y_{0})), \qquad d_{2} = (0, 1, f_{y}(x_{0},y_{0})).
$$

El plano que pasa por $(x_{0},y_{0},f(x_{0},y_{0}))$ y contiene ambos vectores tiene forma paramétrica:

$$
(x,y,z) = (x_{0},y_{0},f(x_{0},y_{0})) + s\,d_{1} + t\,d_{2}.
$$

El plano tangente combina las dos pendientes parciales.

### Deducción de la ecuación cartesiana del plano

De la forma paramétrica $(x,y,z) = (x_{0},y_{0},f(x_{0},y_{0})) + s\,d_{1} + t\,d_{2}$ obtenemos:

$$
x = x_{0} + s, \qquad y = y_{0} + t, \qquad \text{y} \qquad z = f(x_{0},y_{0}) + s f_{x}(x_{0},y_{0}) + t f_{y}(x_{0},y_{0}).
$$

Como $s = x - x_{0}$ y $t = y - y_{0}$, podemos escribir:

$$
z = f(x_{0},y_{0}) + f_{x}(x_{0},y_{0})(x - x_{0}) + f_{y}(x_{0},y_{0})(y - y_{0}),
$$

lo que nos entrega la función lineal afín $L(x,y)$ que aproxima el gráfico de $f$ cerca del punto $(x_{0},y_{0},f(x_{0},y_{0}))$:

$$
L(x,y) = f(x_{0},y_{0}) + f_{x}(x_{0},y_{0})(x - x_{0}) + f_{y}(x_{0},y_{0})(y - y_{0}).
$$

### Interpretación del plano tangente

El plano tangente es el candidato natural a mejor aproximación lineal local:

$$
f(x,y) \approx L(x,y).
$$

En términos de incrementos, $\Delta x = x - x_{0}$, $\Delta y = y - y_{0}$, la variación de la función se aproxima por:

$$
\Delta f \approx f_{x}(x_{0},y_{0})\Delta x + f_{y}(x_{0},y_{0})\Delta y.
$$

Este modelo es sencillo: solo contiene términos de primer orden.

### Ejemplo: un paraboloide

Consideremos la función escalar de dos variables cuyo gráfico ya sabemos que es un paraboloide:

$$
f(x,y) = x^{2} + y^{2}.
$$

Podemos calcular sus derivadas parciales:

$$
f_{x}(x,y) = 2x, \qquad f_{y}(x,y) = 2y.
$$

Estamos interesados en trabajar cerca del punto $(1,2,f(1,2)) = (1,2,5)$, por lo que tenemos:

$$
f(1,2) = 5, \qquad f_{x}(1,2) = 2, \qquad f_{y}(1,2) = 4.
$$

El plano tangente es el gráfico de la función lineal afín:

$$
L(x,y) = 5 + 2(x - 1) + 4(y - 2).
$$

Este plano tangente se puede escribir también como:

$$
z = -5 + 2x + 4y.
$$

#### Aproximación lineal con el paraboloide

Usemos la función lineal afín para aproximar el valor de $f(1.01, 2.02)$, lo que debería ser apropiado ya que $(1.01, 2.02)$ está cercano a $(1, 2)$:

$$
\begin{aligned}
f(1.01, 2.02) &\approx L(1.01, 2.02) \\
&= 5 + 2(0.01) + 4(0.02) \\
&= 5.10.
\end{aligned}
$$

Veamos si nos da una buena aproximación. El valor exacto es:

$$
f(1.01, 2.02) = (1.01)^{2} + (2.02)^{2} = 5.1005
$$

y así vemos que el error es:

$$
\vert f(1.01, 2.02) - L(1.01, 2.02) \vert = \vert 5.1005 - 5.10 \vert = 0.0005.
$$

¿Cómo saber sistemáticamente si el plano tangente es una buena aproximación? Para responder aparece el concepto de **diferenciabilidad** *(Nota: "diferenciabildiad" en el original)*.

## Diferenciabilidad en dos variables

### Definición

Sea $f:\mathbb{R}^{2}\rightarrow\mathbb{R}$ y $(x_{0},y_{0})$ tal que las derivadas parciales $f_{x}(x_{0},y_{0})$, $f_{y}(x_{0},y_{0})$ existen. Decimos que $f$ es **diferenciable** en $(x_{0},y_{0})$ si:

$$
\lim_{(h,k)\rightarrow(0,0)} \frac{\vert f(x_{0}+h, y_{0}+k) - (f(x_{0},y_{0}) + f_{x}(x_{0},y_{0})h + f_{y}(x_{0},y_{0})k) \vert}{\sqrt{h^{2}+k^{2}}} = 0.
$$

En palabras decimos que la función es diferenciable en un punto $(x_{0},y_{0})$ si la podemos aproximar de buena forma por su plano tangente.

### Advertencia: las derivadas parciales no bastan

Definamos una función definida por partes:

$$
f(x,y) = \begin{cases} \dfrac{xy}{x^{2}+y^{2}}, & (x,y) \neq (0,0), \\ 0, & (x,y) = (0,0). \end{cases}
$$

Para calcular las derivadas parciales en $(0,0)$ debemos ocupar la definición:

$$
f_{x}(0,0) = \lim_{h\rightarrow 0}\frac{f(0+h,0)-f(0,0)}{h} = 0, \qquad f_{y}(0,0) = \lim_{k\rightarrow 0}\frac{f(0,0+k)-f(0,0)}{k} = 0.
$$

El plano tangente en $(0,0,0)$ sería $z = 0$. Sin embargo, sobre la recta $y = x$:

$$
f(x,x) = \frac{1}{2}.
$$

Por tanto, $f$ no es diferenciable (ni continua) en $(0,0)$.

> La existencia de derivadas parciales no garantiza que el plano tangente sea una buena aproximación de la función.

## Aplicación: sensibilidad de una predicción

Supongamos que queremos estudiar cómo varía el precio de una vivienda utilizando dos características:

* $m =$ superficie, medida en metros cuadrados,

* $a =$ antigüedad, medida en años.

Podemos considerar un modelo dado por una función como la siguiente:

$$
P(m,a) = 80 + 1.2m - 0.8a + 0.004ma,
$$

donde $P(m,a)$ representa el precio estimado, en millones de pesos.

¿Cómo cambia la predicción dada por el modelo si modificamos ligeramente alguna (o ambas) de las variables superficie o antigüedad?

### Atención: el modelo no es lineal

Como podemos ver, la función $P = P(m,a)$ contiene el término cuadrático $0.004ma$. Este término representa una **interacción** entre las dos características:

* el efecto de aumentar la superficie depende de la antigüedad;

* el efecto de aumentar la antigüedad depende de la superficie.

Por ello, el gráfico de $P = P(m,a)$ no es un plano. Sin embargo, cerca de una vivienda de referencia determinada por valores $(m_{0},a_{0})$, podremos aproximarlo mediante un plano tangente.

### Una vivienda de referencia

Consideremos una vivienda con $m_{0} = 100\text{ m}^{2}$, $a_{0} = 10\text{ años}$. El precio predicho por el modelo es:

$$
\begin{aligned}
P(100,10) &= 80 + 1.2(100) - 0.8(10) + 0.004(100)(10) \\
&= 196.
\end{aligned}
$$

Por lo tanto, el modelo predice un precio de **196 millones de pesos**.

### Sensibilidad respecto de cada característica

Las derivadas parciales del modelo son:

$$
P_{m}(m,a) = 1.2 + 0.004a, \qquad P_{a}(m,a) = -0.8 + 0.004m.
$$

En la vivienda de referencia obtenemos:

$$
P_{m}(100,10) = 1.24, \qquad P_{a}(100,10) = -0.4.
$$

#### Interpretación de las derivadas parciales

Cerca de la vivienda de referencia $(m_{0},a_{0}) = (100,10)$:

* Si la superficie aumenta en un metro cuadrado y la antigüedad se mantiene fija, el precio predicho aumenta aproximadamente en **1.24 millones de pesos**.

* Si la antigüedad aumenta en un año y la superficie se mantiene fija, el precio predicho disminuye aproximadamente en **0.4 millones de pesos**.

Las derivadas parciales miden la sensibilidad local del modelo respecto de cada característica.

> **PERO ATENCIÓN:** Las sensibilidades $P_{m} = 1.24$ y $P_{a} = -0.4$ tienen unidades diferentes: millones de pesos por metro cuadrado y millones de pesos por año, respectivamente. No podemos comparar directamente sus magnitudes para decidir qué variable es "más importante". Para comparar efectos puede ser necesario normalizar las variables.

### El plano tangente del modelo

La aproximación lineal de $P$ alrededor de $(100, 10)$ es:

$$
L(m,a) = P(100,10) + P_{m}(100,10)(m - 100) + P_{a}(100,10)(a - 10).
$$

Por lo tanto:

$$
L(m,a) = 196 + 1.24(m - 100) - 0.4(a - 10).
$$

El plano tangente es un modelo lineal local que aproxima al modelo original cerca de la vivienda de referencia.

### Una predicción rápida y evaluación del error

Queremos estimar el precio de una vivienda con $m = 103\text{ m}^{2}$, $a = 12\text{ años}$. Usando el plano tangente:

$$
\begin{aligned}
P(103,12) &\approx L(103,12) \\
&= 196 + 1.24(103 - 100) - 0.4(12 - 10) \\
&= 196 + 1.24(3) - 0.4(2) \\
&= 198.92.
\end{aligned}
$$

La predicción aproximada es **198.92 millones de pesos**.

#### ¿Qué tan buena fue la aproximación?

El valor exacto entregado por el modelo es:

$$
P(103,12) = 80 + 1.2(103) - 0.8(12) + 0.004(103)(12) = 198.944.
$$

La aproximación mediante el plano tangente fue $L(103,12) = 198.92$. Por tanto, el error absoluto es:

$$
\vert P(103,12) - L(103,12) \vert = 0.024.
$$

Es decir, en este ejemplo el error es de aproximadamente **24 000 pesos**.

### Cambios simultáneos y propagación de errores de medición

Si la superficie cambia en $\Delta m$ y la antigüedad cambia en $\Delta a$, entonces:

$$
\Delta P \approx P_{m}(100,10)\Delta m + P_{a}(100,10)\Delta a.
$$

En nuestro ejemplo:

$$
\Delta P \approx 1.24\Delta m - 0.4\Delta a.
$$

Esta fórmula permite:

* estimar rápidamente el cambio en una predicción;

* cuantificar la sensibilidad del modelo;

* estudiar el efecto de errores de medición.

#### Propagación de errores de medición

Supongamos que las mediciones contienen errores:

$$
\vert \Delta m \vert \le 2, \qquad \vert \Delta a \vert \le 1.
$$

Entonces, aproximadamente:

$$
\begin{aligned}
\vert \Delta P \vert &\approx \vert 1.24\Delta m - 0.4\Delta a \vert \\
&\le 1.24\vert \Delta m \vert + 0.4\vert \Delta a \vert \\
&\le 1.24(2) + 0.4(1) \\
&= 2.88.
\end{aligned}
$$

Los errores de medición podrían producir un error aproximado de hasta **2.88 millones de pesos** en la predicción.

### El error aparece explícitamente y verificación de diferenciabilidad

Para ver qué pasa cerca de $(100, 10)$, escribamos con $h, k$ números reales pequeños:

$$
m = 100 + h, \qquad a = 10 + k.
$$

Luego de unos cálculos simples obtenemos:

$$
P(100+h, 10+k) = 196 + 1.24h - 0.4k + 0.004hk.
$$

Usando la forma del plano tangente podemos escribir:

$$
P(100+h, 10+k) = \underbrace{196 + 1.24h - 0.4k}_{L(100+h, 10+k)} + \underbrace{0.004hk}_{\text{error}}.
$$

De esta forma, si denotamos como:

$$
R(h,k) = \vert P(100+h, 10+k) - L(100+h, 10+k) \vert
$$

el error que cometemos en el precio estimado usando el modelo lineal cuando existe una perturbación de las características de $(h, k)$, vemos que:

$$
R(h,k) = \vert 0.004hk \vert.
$$

#### La diferenciabilidad implica que el plano tangente es la mejor aproximación lineal afín

No basta con pedir que el error $R(h,k)$ tienda a cero. Queremos que el error sea pequeño en comparación con el tamaño del desplazamiento:

$$
\Vert (h,k) \Vert_{2} = \sqrt{h^{2}+k^{2}}.
$$

La condición correcta, como ya vimos, es que la función sea diferenciable, es decir, que tengamos el límite:

$$
\lim_{(h,k)\rightarrow(0,0)} \frac{R(h,k)}{\sqrt{h^{2}+k^{2}}} = 0.
$$

En palabras podemos decir que necesitamos que el error desaparezca más rápidamente que la distancia recorrida.

#### Verificación para el modelo de la vivienda

En nuestro ejemplo teníamos $(m_{0}=100, a_{0}=10)$ y habíamos encontrado que $R(h,k) = \vert 0.004hk \vert$. Como sabemos que siempre se cumple que $\vert hk \vert \le h^{2}/2 + k^{2}/2$, tenemos:

$$
0 \le \frac{\vert R(h,k) \vert}{\sqrt{h^{2}+k^{2}}} \le 0.002\sqrt{h^{2}+k^{2}} \xrightarrow[(h,k)\rightarrow(0,0)]{} 0.
$$

Por lo tanto, el modelo es diferenciable y el plano tangente entrega una aproximación de primer orden válida. *(En general, este tipo de justificación es difícil de realizar).*

## Resumen de la Clase 6

* Consideramos funciones escalares de dos variables.

* Nos interesa encontrar aproximaciones de funciones.

* Estas aproximaciones son funciones lineales afines cuyos gráficos son planos.

* Aparecen las derivadas parciales como herramienta fundamental para encontrar estas aproximaciones.

* Las derivadas parciales indican cómo varía el valor de una función si muevo una de las variables y dejo constante la otra.

* La diferenciabilidad garantiza que el plano es una buena aproximación local de la función original.

* Las derivadas parciales por sí solas no garantizan que esta aproximación sea buena.

* El plano tangente cuantifica sensibilidad y propagación de errores.

**Preguntas siguientes:** ¿Qué ocurre con funciones escalares de tres o más variables? ¿Qué ocurre si nos movemos en una dirección arbitraria?