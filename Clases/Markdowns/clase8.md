# Clase 8: Gradiente y Regla de la Cadena

**Cálculo para Ciencia de Datos**
Capítulo 3. Derivadas y Optimización.
Eduardo Cerpa
Instituto de Ingeniería Matemática y Computacional
Facultad de Matemáticas
Pontificia Universidad Católica de Chile
2do semestre 2026

## Repaso de la clase anterior

En la clase anterior:

* La matriz $Df(x_{0})$ define la aplicación lineal que aproxima la función $f$ cerca de $x_{0}$.

* Para funciones vectoriales, se representa mediante la matriz jacobiana.

* Para funciones escalares, la información se organiza en el gradiente.

* Hemos definido la derivada direccional de $f$ en $x_{0}$ en la dirección $u$, la que denotamos por $D_{u}f(x_{0})$.

* Si $e_{i}$ denota un vector canónico, entonces tenemos $D_{e_{i}}f(x_{0}) = \dfrac{\partial f}{\partial x_{i}}(x_{0})$.

## Gradiente y derivada direccional

### Cálculo usando la aproximación lineal afín

Tenemos una función escalar $f$ de $n$ variables y nos damos $x_{0}, u \in \mathbb{R}^{n}$. Como al final de la clase anterior, volvamos a definir la función $g:\mathbb{R}\rightarrow\mathbb{R}$ de la forma:

$$
g(t) = f(x_{0}+tu).
$$

Con la definición que dimos de derivada direccional, tenemos que:

$$
D_{u}f(x_{0}) = g^{\prime}(0).
$$

Veamos ahora que usando la aproximación lineal afín obtenemos:

$$
g^{\prime}(0) = \lim_{t\rightarrow 0}\frac{f(x_{0}+tu)-f(x_{0})}{t} = \lim_{t\rightarrow 0}\frac{\nabla f(x_{0})\cdot(tu)}{t} = \nabla f(x_{0})\cdot u.
$$

Luego, para una función escalar:

$$
D_{u}f(x_{0}) = \nabla f(x_{0})\cdot u.
$$

El gradiente permite calcular todas las derivadas direccionales conociendo el vector $u$.

### Ejemplo de derivada direccional

Sea:

$$
f(x,y) = x^{2} + xy + 2y^{2}.
$$

Entonces:

$$
\nabla f(x,y) = (2x+y, x+4y).
$$

En $(1, 1)$:

$$
\nabla f(1,1) = (3,5).
$$

Para el vector unitario $u = \left(\dfrac{3}{5}, \dfrac{4}{5}\right)$, tenemos:

$$
D_{u}f(1,1) = (3,5)\cdot\left(\frac{3}{5}, \frac{4}{5}\right) = \frac{29}{5}.
$$

### ¿Por qué usamos vectores unitarios?

Si reemplazamos $u$ por $2u$, recorremos la misma recta al doble de rapidez:

$$
D_{2u}f(x_{0}) = 2D_{u}f(x_{0}).
$$

Para comparar direcciones geométricas, sin que este escalamiento sea un factor, usamos:

$$
\Vert u \Vert = 1.
$$

Si partimos de una dirección cualquiera $v \neq 0$, normalizamos:

$$
u = \frac{v}{\Vert v \Vert}.
$$

## Direcciones de máximo crecimiento y descenso

### ¿En qué dirección crece más la función?

Tenemos una función escalar $f$ de $n$ variables y nos damos $x_{0}, u \in \mathbb{R}^{n}$, con $\Vert u \Vert = 1$. Así:

$$
D_{u}f(x_{0}) = \nabla f(x_{0})\cdot u.
$$

Si $\theta$ es el ángulo entre los vectores $\nabla f(x_{0})$ y $u$, podemos escribir:

$$
D_{u}f(x_{0}) = \Vert \nabla f(x_{0}) \Vert \cos\theta.
$$

Podemos ver que la tasa de cambio depende del alineamiento entre la dirección elegida y el gradiente. Explotemos este hecho para buscar la dirección de máximo crecimiento de $f$ cuando estoy parado en $x = x_{0}$.

### Dirección de máximo crecimiento

Partamos de la igualdad anterior (recordemos que usamos que $\Vert u \Vert = 1$):

$$
D_{u}f(x_{0}) = \Vert \nabla f(x_{0}) \Vert \cos\theta
$$

donde $\theta$ es el ángulo entre $u$ y $\nabla f(x_{0})$. Sabemos que $\cos(\theta)$ es un número entre $-1$ y $1$, por lo que podemos asegurar que para cualquier vector $u$ tendremos:

$$
D_{u}f(x_{0}) \le \Vert \nabla f(x_{0}) \Vert
$$

*(Nota: en la diapositiva 8 figura* $D_{u}f(x_{0}) \le \nabla f(x_{0})$*, correspondiente a la norma* $\Vert \nabla f(x_{0}) \Vert$*)* y además que si $u$ y $\nabla f(x_{0})$ apuntan en la misma dirección, entonces la desigualdad se vuelve igualdad. Esto último ocurre cuando la dirección $u$ viene dada por:

$$
u_{\max} = \frac{\nabla f(x_{0})}{\Vert \nabla f(x_{0}) \Vert}.
$$

> El gradiente, si no es el vector $0$, entonces apunta en la dirección de máximo crecimiento local.

### Dirección de máximo descenso

De nuevo partimos de:

$$
D_{u}f(x_{0}) = \Vert \nabla f(x_{0}) \Vert \cos\theta
$$

donde $\theta$ es el ángulo entre $u$ y $\nabla f(x_{0})$. Ahora nos interesa el menor valor posible, lo que se alcanza cuando $\theta = \pi$, es decir, cuando $u$ apunta en la dirección de $-\nabla f(x_{0})$, es decir, cuando $u$ viene dada por:

$$
u_{\min} = -\frac{\nabla f(x_{0})}{\Vert \nabla f(x_{0}) \Vert}.
$$

> El gradiente negativo, si no es el vector $0$, entonces apunta en la dirección de máximo descenso local.

### Tres direcciones especiales

Para $\nabla f(x_{0}) \neq 0$ y $\Vert u \Vert = 1$:

* $u$ paralelo al gradiente: $D_{u}f(x_{0}) = \Vert \nabla f(x_{0}) \Vert$.

* $u$ ortogonal al gradiente: $D_{u}f(x_{0}) = 0$.

* $u$ opuesto al gradiente: $D_{u}f(x_{0}) = -\Vert \nabla f(x_{0}) \Vert$.

## Regla de la cadena

### Los modelos de Ciencia de Datos son composiciones

Un modelo suele aplicar varias transformaciones sucesivas:

$$
x \in \mathbb{R}^{n} \xrightarrow{f} z \in \mathbb{R}^{m} \xrightarrow{g} y \in \mathbb{R}^{p}.
$$

La salida final es:

$$
y = (g \circ f)(x) = g(f(x)).
$$

Ejemplos:

* transformación de características seguida de una predicción;

* modelo lineal seguido de una función logística;

* capas sucesivas de una red neuronal;

* predicción seguida de una función de pérdida.

### Pregunta fundamental

Supongamos que perturbamos la entrada:

$$
x \mapsto x + h
$$

Queremos comprender cómo se propaga ese cambio:

$$
h \mapsto f(x+h) - f(x) \mapsto g(f(x+h)) - g(f(x)).
$$

¿Cómo combinar las derivadas de $f$ y $g$?

### Recordatorio: regla de la cadena en una variable

Sean $f:\mathbb{R}\rightarrow\mathbb{R}$, $g:\mathbb{R}\rightarrow\mathbb{R}$, $h = g \circ f$. Entonces:

$$
h^{\prime}(x) = g^{\prime}(f(x))f^{\prime}(x).
$$

Interpretación:

$$
\frac{dh}{dx} = \frac{dg}{df}\frac{df}{dx}.
$$

El cambio total es el producto de los cambios locales.

#### Un ejemplo en una variable

Sea:

$$
h(x) = e^{x^{2}+1}.
$$

Definimos la variable intermedia $u = f(x) = x^{2}+1$, $g(u) = e^{u}$. Entonces:

$$
h^{\prime}(x) = g^{\prime}(f(x))f^{\prime}(x) = e^{x^{2}+1}(2x).
$$

La derivada se obtiene multiplicando las sensibilidades de las dos etapas.

### Regla de la cadena: enunciado

Sean $f:\mathbb{R}^{n}\rightarrow\mathbb{R}^{m}$, $g:\mathbb{R}^{m}\rightarrow\mathbb{R}^{p}$. Supongamos que $f$ es diferenciable en $x_{0}$ y que $g$ es diferenciable en $y_{0} = f(x_{0})$. Entonces $h = g \circ f$ es diferenciable en $x_{0}$ y:

$$
Dh(x_{0}) = D(g \circ f)(x_{0}) = Dg(f(x_{0}))\,Df(x_{0}).
$$

Esta es una identidad entre matrices jacobianas, que se puede interpretar también en términos de las transformaciones lineales que aparecen cuando aproximamos funciones vectoriales por funciones lineales afines.

### Forma matricial y dimensiones

En términos de matrices jacobianas:

$$
J_{g\circ f}(x_{0}) = J_{g}(f(x_{0}))J_{f}(x_{0}).
$$

Las dimensiones explican el orden del producto:

$$
\underbrace{J_{g}(f(x_{0}))}_{p \times m} \underbrace{J_{f}(x_{0})}_{m \times n} = \underbrace{J_{g\circ f}(x_{0})}_{p \times n}.
$$

Un desplazamiento $k \in \mathbb{R}^{n}$ fluye de derecha a izquierda:

$$
k \longmapsto \xrightarrow{J_{f}(x_{0})} J_{f}(x_{0})k \longmapsto \xrightarrow{J_{g}(f(x_{0}))} J_{g}(f(x_{0}))J_{f}(x_{0})k.
$$

#### ¿Por qué el orden no puede invertirse?

La matriz $J_{f}(x_{0})$ recibe vectores de $\mathbb{R}^{n}$ y entrega vectores de $\mathbb{R}^{m}$:

$$
J_{f}(x_{0}) : \mathbb{R}^{n} \rightarrow \mathbb{R}^{m}.
$$

Luego $J_{g}(f(x_{0}))$ recibe ese resultado:

$$
J_{g}(f(x_{0})) : \mathbb{R}^{m} \rightarrow \mathbb{R}^{p}.
$$

Por tanto, $J_{g}(f(x_{0}))J_{f}(x_{0})$ respeta el orden de aplicación de las funciones. Primero actúa la matriz que aparece más a la derecha.

### Idea de la demostración

Para encontrar la matriz jacobiana de la función $h = g \circ f$ debemos encontrar una matriz $J_{h}(x_{0})$ tal que la siguiente sea una buena aproximación:

$$
h(x_{0}+k) - h(x_{0}) \approx J_{h}(x_{0})k
$$

para un desplazamiento pequeño $k$. Usaremos sucesivamente que $f$ tiene una buena aproximación en $x_{0}$ y que $g$ tiene una buena aproximación en $f(x_{0})$. Esto quiere decir que:

$$
f(x_{0}+k) - f(x_{0}) \approx Df(x_{0})k,
$$

y que:

$$
g(y) - g(y_{0}) \approx Dg(y_{0})(y - y_{0}).
$$

Usemos esto último con $y_{0} = f(x_{0})$ e $y = f(x_{0}+k)$ para escribir:

$$
\begin{aligned} g(f(x_{0}+k)) - g(f(x_{0})) &\approx Dg(f(x_{0}))(f(x_{0}+k) - f(x_{0})) \\ &\approx Dg(f(x_{0}))Df(x_{0})k. \end{aligned}
$$

Que es lo que queríamos obtener. *(La demostración rigurosa debe estudiar en detalle todas las aproximaciones).*

### Ejemplo matricial

#### Definición de las funciones

Consideremos:

$$
f:\mathbb{R}^{2}\rightarrow\mathbb{R}^{2}, \qquad f(x,y) = \begin{pmatrix} u(x,y) \\ v(x,y) \end{pmatrix} = \begin{pmatrix} x^{2}+y \\ xy \end{pmatrix},
$$

y:

$$
g:\mathbb{R}^{2}\rightarrow\mathbb{R}, \qquad g(u,v) = u^{2} + e^{v}.
$$

La composición es:

$$
h(x,y) = (g \circ f)(x,y) = (x^{2}+y)^{2} + e^{xy}.
$$

#### Jacobianas

La jacobiana de $f$ es:

$$
J_{f}(x,y) = \begin{pmatrix} 2x & 1 \\ y & x \end{pmatrix}.
$$

La jacobiana de $g$ es:

$$
J_{g}(u,v) = \begin{pmatrix} 2u & e^{v} \end{pmatrix}.
$$

Las dimensiones son $J_{f} \in \mathbb{R}^{2\times 2}$, $J_{g} \in \mathbb{R}^{1\times 2}$, por lo que:

$$
J_{h} = J_{g}J_{f} \in \mathbb{R}^{1\times 2}.
$$

#### Producto

Por la regla de la cadena:

$$
\begin{aligned} J_{h}(x,y) &= J_{g}(f(x,y))J_{f}(x,y) \\ &= \begin{pmatrix} 2u & e^{v} \end{pmatrix} \begin{pmatrix} 2x & 1 \\ y & x \end{pmatrix} \\ &= \begin{pmatrix} 4xu + ye^{v} & 2u + xe^{v} \end{pmatrix}. \end{aligned}
$$

Sustituyendo $u = x^{2}+y$ y $v = xy$:

$$
J_{h}(x,y) = \begin{pmatrix} 4x(x^{2}+y) + ye^{xy} & 2(x^{2}+y) + xe^{xy} \end{pmatrix}.
$$

#### Interpretación del resultado

Como $h:\mathbb{R}^{2}\rightarrow\mathbb{R}$, $J_{h}(x,y) = \begin{pmatrix} h_{x}(x,y) & h_{y}(x,y) \end{pmatrix}$. Por tanto:

$$
h_{x}(x,y) = 4x(x^{2}+y) + ye^{xy}
$$

y

$$
h_{y}(x,y) = 2(x^{2}+y) + xe^{xy}.
$$

El producto matricial calculó simultáneamente las dos derivadas parciales.

## Resumen

* Relacionamos la derivada direccional con el gradiente.

* Usamos esa relación para encontrar las direcciones de máximo crecimiento y máximo descenso.

* Vimos la regla de la cadena para encontrar matrices jacobianas de composición de funciones vectoriales.

* La regla de la cadena compone aproximaciones lineales:

  $$
  D(g \circ f)(x) = Dg(f(x))Df(x).
  $$

  El orden y las dimensiones se explican por los espacios de entrada y salida.