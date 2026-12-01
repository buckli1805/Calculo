# Clase 9: Continuación Regla de la Cadena

**Cálculo para Ciencia de Datos**
Capítulo 3. Derivadas y Optimización.
Eduardo Cerpa
Instituto de Ingeniería Matemática y Computacional
Facultad de Matemáticas
Pontificia Universidad Católica de Chile
2do semestre 2026

## Repaso de la clase anterior

En la clase anterior:

* Relacionamos la derivada direccional con el gradiente.

* Usamos esa relación para encontrar las direcciones de máximo crecimiento y máximo descenso.

* Vimos la regla de la cadena para encontrar matrices jacobianas de composición de funciones vectoriales.

* La regla de la cadena compone aproximaciones lineales:

  $$
  D(g \circ f)(x) = Dg(f(x))Df(x).
  $$

  El orden y las dimensiones se explican por los espacios de entrada y salida.

**¿Qué haremos hoy?** Continuar con la Regla de la Cadena.

## Regla de la cadena: enunciado y notación matricial

### Enunciado

Consideremos dos funciones:

$$
f:\mathbb{R}^{n}\rightarrow\mathbb{R}^{m}, \qquad g:\mathbb{R}^{m}\rightarrow\mathbb{R}^{p}.
$$

Supongamos que $f$ es diferenciable en $x_{0}$ y que $g$ es diferenciable en $y_{0} = f(x_{0})$. Entonces la función $h = g \circ f$ es diferenciable en $x_{0}$ y tenemos que:

$$
Dh(x_{0}) = D(g \circ f)(x_{0}) = Dg(f(x_{0}))\,Df(x_{0}).
$$

Esta es una identidad entre matrices jacobianas, que se puede interpretar también en términos de las transformaciones lineales que aparecen cuando aproximamos funciones vectoriales por funciones lineales afines.

### Notación matricial y dimensiones

En términos de matrices jacobianas:

$$
J_{g\circ f}(x_{0}) = J_{g}(f(x_{0}))J_{f}(x_{0}).
$$

Las dimensiones explican el orden del producto:

$$
\underbrace{J_{g\circ f}(x_{0})}_{p \times n} = \underbrace{J_{g}(f(x_{0}))}_{p \times m} \underbrace{J_{f}(x_{0})}_{m \times n}
$$

El efecto de un desplazamiento $k \in \mathbb{R}^{n}$ en la variable $x$, se propaga de la siguiente manera:

$$
k \longmapsto \xrightarrow{J_{f}(x_{0})} J_{f}(x_{0})k \longmapsto \xrightarrow{J_{g}(f(x_{0}))} J_{g}(f(x_{0}))J_{f}(x_{0})k.
$$

## Forma coordenada de la regla de la cadena

Tenemos tres funciones vectoriales:

$$
f:\mathbb{R}^{n}\rightarrow\mathbb{R}^{m}, \qquad g:\mathbb{R}^{m}\rightarrow\mathbb{R}^{p}, \qquad h:\mathbb{R}^{n}\rightarrow\mathbb{R}^{p},
$$

con sus respectivas funciones componentes:

$$
f = (f_{1}, \dots, f_{m}), \qquad g = (g_{1}, \dots, g_{p}), \qquad h = (h_{1}, \dots, h_{p}).
$$

Para no confundirnos denotemos $x = (x_{1}, \dots, x_{n})$ las variables de $f$ y de $h$. Denotemos $y = (y_{1}, \dots, y_{m})$ las variables de $g$. Escribamos la fórmula matricial:

$$
Dh(x_{0}) = Dg(f(x_{0}))Df(x_{0}).
$$

Escribiendo esta igualdad de matrices para el coeficiente en la posición $(i, j)$ llegamos a:

$$
\frac{\partial h_{i}}{\partial x_{j}}(x) = \sum_{k=1}^{m} \frac{\partial g_{i}}{\partial y_{k}}(f(x))\frac{\partial f_{k}}{\partial x_{j}}(x).
$$

## Árbol computacional de la composición

### Recordemos el ejemplo matricial de la clase anterior

Consideremos:

$$
f(x,y) = \begin{pmatrix} x^{2}+y \\ xy \end{pmatrix}, \qquad g(u,v) = u^{2} + e^{v}.
$$

Sus jacobianas son:

$$
J_{f}(x,y) = \begin{pmatrix} 2x & 1 \\ y & x \end{pmatrix}, \qquad J_{g}(u,v) = \begin{pmatrix} 2u & e^{v} \end{pmatrix}.
$$

Definimos la composición como:

$$
h(x,y) = g(f(x,y)) = (x^{2}+y)^{2} + e^{xy}.
$$

Ya sea por cálculo directo en esta última expresión o por Regla de la Cadena llegamos a:

$$
h_{x}(x,y) = 4x(x^{2}+y) + ye^{xy} \qquad \text{y} \qquad h_{y}(x,y) = 2(x^{2}+y) + xe^{xy}.
$$

### Grafo de dependencias y cálculo de $\dfrac{\partial h}{\partial x}$ y $\dfrac{\partial h}{\partial y}$

*(Representación del árbol computacional de las diapositivas 8 y 9)*:

* **Nodos de entrada:** $x$, $y$.

* **Nodos intermedios:** $u = x^{2} + y$, $v = xy$.

* **Nodo de salida:** $h = u^{2} + e^{v}$.

* **Aristas y derivadas locales:**

  * $x \xrightarrow{u_{x} = 2x} u \xrightarrow{h_{u} = 2u} h$

  * $x \xrightarrow{v_{x} = y} v \xrightarrow{h_{v} = e^{v}} h$

  * $y \xrightarrow{u_{y} = 1} u \xrightarrow{h_{u} = 2u} h$

  * $y \xrightarrow{v_{y} = x} v \xrightarrow{h_{v} = e^{v}} h$

Cada arista representa una dependencia y su derivada local. Tenemos $f_{1}(x,y) = x^{2}+y$, $f_{2}(x,y) = xy$, $g(u,v) = u^{2}+e^{v}$.

1. **Cálculo de** $\dfrac{\partial h}{\partial x}(x,y)$ **(Diap. 8):** Aplicamos la fórmula coordenada de la Regla de la Cadena, es decir, $\dfrac{\partial h}{\partial x}(x,y) = \sum_{k=1}^{2}\dfrac{\partial g}{\partial y_{k}}(f(x,y))\dfrac{\partial f_{k}}{\partial x}(x,y)$ y obtenemos:

   $$
   \begin{aligned} \frac{\partial h}{\partial x}(x,y) &= \frac{\partial g}{\partial u}(f(x,y))\frac{\partial u}{\partial x}(x,y) + \frac{\partial g}{\partial v}(f(x,y))\frac{\partial v}{\partial x}(x,y) \\ &= 2u \cdot 2x + e^{v}y = 4x(x^{2}+y) + e^{xy}y. \end{aligned}
   $$

2. **Cálculo de** $\dfrac{\partial h}{\partial y}(x,y)$ **(Diap. 9):** Aplicamos la fórmula coordenada de la Regla de la Cadena, es decir, $\dfrac{\partial h}{\partial y}(x,y) = \sum_{k=1}^{2}\dfrac{\partial g}{\partial y_{k}}(f(x,y))\dfrac{\partial f_{k}}{\partial y}(x,y)$ y obtenemos:

   $$
   \begin{aligned} \frac{\partial h}{\partial y}(x,y) &= \frac{\partial g}{\partial u}(f(x,y))\frac{\partial u}{\partial y}(x,y) + \frac{\partial g}{\partial v}(f(x,y))\frac{\partial v}{\partial y}(x,y) \\ &= 2u + e^{v}x = 2(x^{2}+y) + e^{xy}x. \end{aligned}
   $$

### Regla tipo árbol computacional

Supongamos $z = g(u_{1}, \dots, u_{m})$ y $u_{k} = f_{k}(x_{1}, \dots, x_{n})$. Entonces:

$$
\frac{\partial z}{\partial x_{j}} = \sum_{k=1}^{m}\frac{\partial z}{\partial u_{k}}\frac{\partial u_{k}}{\partial x_{j}}.
$$

* **Interpretación:** Multiplicar derivadas a lo largo de cada camino y sumar entre caminos.

* Cada índice $k$ corresponde al camino $x_{j} \longrightarrow u_{k} \longrightarrow z$.

* **Ejemplo:** Para los caminos $x \xrightarrow{u_{x}=2x} u \xrightarrow{h_{u}=2u} h$ y $x \xrightarrow{v_{x}=y} v \xrightarrow{h_{v}=e^{v}} h$:

  $$
  \frac{\partial h}{\partial x} = \frac{\partial h}{\partial u}\frac{\partial u}{\partial x} + \frac{\partial h}{\partial v}\frac{\partial v}{\partial x} = 4xu + ye^{v} = 4x(x^{2}+y) + ye^{xy}.
  $$

## Regla de la cadena a lo largo de una trayectoria

Supongamos que $r:\mathbb{R}\rightarrow\mathbb{R}^{3}$ define una trayectoria y que $F:\mathbb{R}^{3}\rightarrow\mathbb{R}$ entrega un valor en cada punto del espacio, representando por ejemplo la temperatura. Escribamos:

$$
r(t) = (x(t), y(t), z(t)) \in \mathbb{R}^{3}, \qquad \varphi(t) = F(r(t)).
$$

La función $\varphi$ va de $\mathbb{R}$ en $\mathbb{R}$, pero es una composición de una función vectorial y una escalar. Para derivarla debemos ocupar la regla de la cadena en varias variables:

$$
\varphi^{\prime}(t) = DF(r(t))Dr(t) = \nabla F(r(t))\cdot r^{\prime}(t),
$$

en donde $r^{\prime}(t) = (x^{\prime}(t), y^{\prime}(t), z^{\prime}(t)) \in \mathbb{R}^{3}$.

En coordenadas (hay tres caminos desde $t$ hasta $\varphi$: pasando por $x=x(t)$, por $y=y(t)$ y por $z=z(t)$):

$$
\varphi^{\prime}(t) = F_{x}(r(t))x^{\prime}(t) + F_{y}(r(t))y^{\prime}(t) + F_{z}(r(t))z^{\prime}(t).
$$

### Ejemplo de trayectoria

Sea:

$$
F(x,y,z) = x^{2}y + yz^{2}, \qquad r(t) = (t, t^{2}, e^{t}).
$$

Entonces:

$$
\nabla F(x,y,z) = (2xy, x^{2}+z^{2}, 2yz) \qquad \text{y} \qquad r^{\prime}(t) = (1, 2t, e^{t}).
$$

Por tanto,

$$
\frac{d}{dt}F(r(t)) = \nabla F(r(t))\cdot r^{\prime}(t).
$$

En $t = 1$, $r(1) = (1, 1, e)$, $\nabla F(r(1)) = (2, 1+e^{2}, 2e)$, $r^{\prime}(1) = (1, 2, e)$, de modo que:

$$
\left.\frac{d}{dt}F(r(t))\right\vert_{t=1} = 2 + 2(1+e^{2}) + 2e^{2} = 4 + 4e^{2}.
$$

## Ejercicios

### Ejercicio 1: cálculo matricial

Sean:

$$
f(x,y) = \begin{pmatrix} x+y \\ x-y \\ xy \end{pmatrix} \qquad \text{y} \qquad g(u,v,w) = u^{2} + vw.
$$

1. Determine las dimensiones de $J_{f}$ y $J_{g}$.

2. Calcule $J_{g\circ f}(x,y)$ como producto matricial.

3. Verifique el resultado derivando directamente $g(f(x,y))$.

#### Solución del ejercicio 1

Tenemos:

$$
J_{f}(x,y) = \begin{pmatrix} 1 & 1 \\ 1 & -1 \\ y & x \end{pmatrix}, \qquad J_{g}(u,v,w) = \begin{pmatrix} 2u & w & v \end{pmatrix}.
$$

Por tanto,

$$
\begin{aligned} J_{g\circ f} &= \begin{pmatrix} 2u & w & v \end{pmatrix} \begin{pmatrix} 1 & 1 \\ 1 & -1 \\ y & x \end{pmatrix} \\ &= \begin{pmatrix} 2u + w + vy & 2u - w + vx \end{pmatrix}. \end{aligned}
$$

Sustituyendo $u = x+y$, $v = x-y$ y $w = xy$ se obtiene la jacobiana final:

$$
J_{g\circ f} = \begin{pmatrix} 2(x+y) + xy + (x-y)y & 2(x+y) - xy + (x-y)x \end{pmatrix}.
$$

### Ejercicio 2: árbol computacional

Sean:

$$
u = x^{2} + y, \qquad v = \sin(xy), \qquad z = e^{u+v}.
$$

1. Dibuje el árbol de dependencias.

2. Enumere los caminos desde $x$ hasta $z$.

3. Calcule $\partial z/\partial x$ multiplicando a lo largo de cada camino y sumando las contribuciones.

## Resumen

* Recordamos la regla de la cadena en su forma matricial:

  $$
  D(g \circ f)(x) = Dg(f(x))Df(x).
  $$

* Hicimos explícita la fórmula por coordenadas.

* Introdujimos la fórmula árbol computacional.

* Producto matricial, fórmula coordenada y árbol computacional son tres representaciones del mismo cálculo.

* Vimos ejercicios y ejemplos.