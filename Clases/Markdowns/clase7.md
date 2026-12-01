# Clase 7: Derivadas direccionales y gradiente

**Cálculo para Ciencia de Datos**
Capítulo 3. Derivadas y Optimización.
Eduardo Cerpa
Instituto de Ingeniería Matemática y Computacional
Facultad de Matemáticas
Pontificia Universidad Católica de Chile
2do semestre 2026

## Repaso de la clase anterior

En la clase anterior:

* Consideramos funciones escalares de dos variables.

* Buscamos aproximar funciones usando funciones lineales afines cuyos gráficos son planos.

* Aparecen las derivadas parciales como herramienta fundamental para encontrar estas aproximaciones.

* Las derivadas parciales indican cómo varía el valor de una función si muevo una de las variables y dejo constante la otra.

* La diferenciabilidad garantiza que el plano es una buena aproximación local de la función original.

* Las derivadas parciales por sí solas no garantizan que esta aproximación sea buena.

* El plano tangente cuantifica sensibilidad y propagación de errores.

**Preguntas siguientes:** ¿Qué ocurre con funciones escalares de tres o más variables? ¿Qué ocurre si nos movemos en una dirección arbitraria?

## Dimensión dos, funciones escalares

Consideremos $f:\mathbb{R}^{2}\rightarrow\mathbb{R}$ una función escalar de dos variables. Si las derivadas parciales existen en $(x_{0},y_{0})$, entonces definimos el **gradiente** de $f$ en ese punto como:

$$
\nabla f(x_{0},y_{0}) = \begin{pmatrix} f_{x}(x_{0},y_{0}) \\ f_{y}(x_{0},y_{0}) \end{pmatrix}
$$

Un resultado muy útil para asegurar que el plano tangente es una buena aproximación de la función:

### Criterio suficiente

Si las dos derivadas parciales de $f$ existen en un entorno de $(x_{0},y_{0})$ y son continuas en $(x_{0},y_{0})$, entonces $f$ es diferenciable en $(x_{0},y_{0})$.

> En la mayoría de los modelos suaves usados en Ciencia de Datos —polinomios, exponenciales, funciones logísticas y sus composiciones— este criterio permite asegurar diferenciabilidad sin volver a la definición.

## Dimensión superior, funciones escalares

Consideremos $f:\mathbb{R}^{n}\rightarrow\mathbb{R}$ una función escalar de $n$ variables. Sea $e_{i}$ el vector que tiene ceros en todas sus componentes, salvo en la $i$-ésima, en la que tiene un $1$. Se define la **derivada parcial con respecto a la variable** $x_{i}$ en $x=x_{0}$ como:

$$
f_{x_{i}}(x_{0}) = \lim_{h\rightarrow 0}\frac{f(x_{0}+he_{i})-f(x_{0})}{h}
$$

Si las $n$ derivadas parciales existen en $x_{0}$, entonces definimos el **gradiente** de $f$ en ese punto como:

$$
\nabla f(x_{0}) = \begin{pmatrix} f_{x_{1}}(x_{0}) \\ \vdots \\ f_{x_{n}}(x_{0}) \end{pmatrix}.
$$

Un resultado muy útil para asegurar que el plano tangente es una buena aproximación de la función:

### Criterio suficiente

Si las $n$ derivadas parciales de $f$ existen en un entorno de $x_{0}$ y son continuas en $x_{0}$, entonces $f$ es diferenciable en $x_{0}$.

## Dimensión superior, funciones vectoriales

Consideremos ahora una función vectorial $f:\mathbb{R}^{n}\rightarrow\mathbb{R}^{m}$. Esta función tiene $m$ funciones coordenadas a las que llamamos componentes $f_{1}, f_{2}, \dots, f_{m}$. Cada una de estas funciones componentes son escalares $f_{k}:\mathbb{R}^{n}\rightarrow\mathbb{R}$.

Todas las derivadas parciales posibles las agrupamos en la **matriz jacobiana**:

$$
J_{f}(x_{0}) = Df(x_{0}) = \begin{pmatrix} \dfrac{\partial f_{1}}{\partial x_{1}}(x_{0}) & \cdots & \dfrac{\partial f_{1}}{\partial x_{n}}(x_{0}) \\ \vdots & \ddots & \vdots \\ \dfrac{\partial f_{m}}{\partial x_{1}}(x_{0}) & \cdots & \dfrac{\partial f_{m}}{\partial x_{n}}(x_{0}) \end{pmatrix}.
$$

*(Nota: en la diapositiva 6 aparecen erratas tipográficas en los subíndices* $\partial f$ *y* $\partial f_{n}$ *en lugar de* $\partial f_{1}$ *y* $\partial f_{m}$*; se mantiene la dimensión correcta explícita de* $m$ *filas y* $n$ *columnas).*

La jacobiana tiene $m$ filas y $n$ columnas.

### Ejemplo vectorial

Sea $F:\mathbb{R}^{2}\rightarrow\mathbb{R}^{2}$ la función vectorial dada por:

$$
F(x,y) = \begin{pmatrix} x^{2}+y \\ e^{x-y} \end{pmatrix}
$$

Las dos funciones componentes son $F_{1}(x,y) = x^{2}+y$, $F_{2}(x,y) = e^{x-y}$. Entonces podemos calcular sus derivadas parciales y formar la matriz jacobiana:

$$
J_{F}(x,y) = \begin{pmatrix} 2x & 1 \\ e^{x-y} & -e^{x-y} \end{pmatrix}
$$

Si evaluamos en un punto particular $(x,y) = (1,1)$, llegamos a:

$$
J_{F}(1,1) = \begin{pmatrix} 2 & 1 \\ 1 & -1 \end{pmatrix}
$$

### Aproximación lineal y diferenciabilidad en funciones vectoriales

El objetivo es el mismo: aproximar la función $f:\mathbb{R}^{n}\rightarrow\mathbb{R}^{m}$ mediante una función lineal afín, que en este caso es:

$$
L(x) = f(x_{0}) + Df(x_{0})(x - x_{0})
$$

Esta función lineal afín se puede obtener si las derivadas parciales existen, pero para asegurar que sea una buena aproximación, debemos tener que $f$ sea diferenciable.

Decimos que $f:\mathbb{R}^{n}\rightarrow\mathbb{R}^{m}$ es **diferenciable** en $x_{0}$ si:

$$
\lim_{h\rightarrow 0}\frac{\Vert f(x_{0}+h) - f(x_{0}) - Df(x_{0})h \Vert}{\Vert h \Vert} = 0.
$$

### Diferenciabilidad implica continuidad

Si $f:\mathbb{R}^{n}\rightarrow\mathbb{R}^{m}$ es diferenciable en $x_{0}$, entonces sabemos que:

$$
\lim_{h\rightarrow 0}\frac{\Vert f(x_{0}+h) - f(x_{0}) - Df(x_{0})h \Vert}{\Vert h \Vert} = 0.
$$

En particular, tenemos que:

$$
\lim_{h\rightarrow 0}\Vert f(x_{0}+h) - f(x_{0}) - Df(x_{0})h \Vert = 0.
$$

Vemos que por desigualdad triangular:

$$
0 \le \Vert f(x_{0}+h) - f(x_{0}) \Vert \le \Vert f(x_{0}+h) - f(x_{0}) - Df(x_{0})h \Vert + \Vert Df(x_{0})h \Vert
$$

Como $Df(x_{0})h \rightarrow 0$ cuando $h \rightarrow 0$, concluimos que $f(x_{0}+h) \rightarrow f(x_{0})$.

Hemos demostrado:

$$
f \text{ diferenciable en } x_{0} \implies f \text{ continua en } x_{0}.
$$

## Derivada direccional: usar una dirección cualquiera

Sea $x_{0}\in\mathbb{R}^{n}$ y sea $u\in\mathbb{R}^{n}$ un vector unitario: $\Vert u \Vert = 1$.

La recta que pasa por $x_{0}$ en dirección $u$ es:

$$
x(t) = x_{0} + tu.
$$

Restringimos una función $f:\mathbb{R}^{n}\rightarrow\mathbb{R}$ a esta recta mediante el uso de una función auxiliar $g:\mathbb{R}\rightarrow\mathbb{R}$:

$$
g(t) = f(x_{0}+tu).
$$

Notar que $g$ es una función de una sola variable (observa $f$ a lo largo de la recta $x(t) = x_{0} + tu$).

### Definición de derivada direccional

La **derivada direccional** de $f$ en $x_{0}$ en dirección unitaria $u$, que denotamos por $D_{u}f(x_{0})$, viene dada por:

$$
D_{u}f(x_{0}) = \lim_{t\rightarrow 0}\frac{f(x_{0}+tu) - f(x_{0})}{t},
$$

si el límite existe. Como $g(t) = f(x_{0}+tu)$, se puede ver fácilmente que:

$$
D_{u}f(x_{0}) = g^{\prime}(0).
$$

Es la tasa de cambio de $f$ por unidad de distancia en la dirección $u$.

### Las derivadas parciales son casos particulares

Sea $e_{i}$ el $i$-ésimo vector de la base canónica. Entonces:

$$
D_{e_{i}}f(x_{0}) = \lim_{t\rightarrow 0}\frac{f(x_{0}+te_{i}) - f(x_{0})}{t} = \frac{\partial f}{\partial x_{i}}(x_{0}).
$$

Por tanto,

$$
D_{e_{i}}f(x_{0}) = f_{x_{i}}(x_{0}).
$$

Las derivadas parciales solo examinan las direcciones coordenadas.

## Resumen

* La matriz $Df(x_{0})$ define la aplicación lineal que aproxima la función $f$ cerca de $x_{0}$.

* Para funciones vectoriales, se representa mediante la matriz jacobiana.

* Para funciones escalares, la información se organiza en el gradiente.

* Hemos definido la derivada direccional de $f$ en $x_{0}$ en la dirección $u$, la que denotamos por $D_{u}f(x_{0})$.

* Si $e_{i}$ denota un vector canónico, entonces tenemos $D_{e_{i}}f(x_{0}) = \dfrac{\partial f}{\partial x_{i}}(x_{0})$.