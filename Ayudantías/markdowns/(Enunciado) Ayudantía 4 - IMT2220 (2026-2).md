Cálculo para Ciencia de Datos
(IMT2220)
Ayudantía 4

# Ayudantía 4

## I. Resumen de Contenido

### Gradiente y Derivada Direccional

Sea $f: \mathbb{R}^n \to \mathbb{R}$ una función escalar cuyas derivadas parciales existen en un punto $x_0 \in \mathbb{R}^n$. Definimos el gradiente de $f$ en $x_0$ como el vector columna

$$
\nabla f(x_0) = \begin{bmatrix}
\frac{\partial f}{\partial x_1}(x_0) \\
\vdots \\
\frac{\partial f}{\partial x_n}(x_0)
\end{bmatrix}
$$

Dado un vector unitario $u \in \mathbb{R}^n$ (es decir, $||u|| = 1$), la derivada direccional de $f$ en $x_0$ en la dirección $u$ se define como

$$
D_u f(x_0) = \lim_{t \to 0} \frac{f(x_0 + tu) - f(x_0)}{t}
$$

Cuando $f$ es diferenciable, esta derivada direccional se calcula directamente a partir del gradiente:

$$
D_u f(x_0) = \nabla f(x_0) \cdot u = ||\nabla f(x_0)|| \cos \theta,
$$

donde $\theta$ es el ángulo entre $u$ y $\nabla f(x_0)$.

### Característica Especial del Gradiente

Si $\nabla f(x_0) \neq 0$:

*   La dirección de máximo crecimiento de $f$ en $x_0$ es

    $$
    u_{max} = \frac{\nabla f(x_0)}{||\nabla f(x_0)||}
    $$

    y allí $D_{u_{max}} f(x_0) = ||\nabla f(x_0)||$ (¿por qué?).
*   La dirección de máximo descenso es

    $$
    u_{min} = -\frac{\nabla f(x_0)}{||\nabla f(x_0)||}
    $$

    con $D_{u_{min}} f(x_0) = -||\nabla f(x_0)||$.
*   Si $u$ es ortogonal a $\nabla f(x_0)$, entonces $D_u f(x_0) = 0$.

### Matriz Jacobiana

Para una función vectorial $f : \mathbb{R}^n \to \mathbb{R}^m$, con funciones componentes $f_1, ..., f_m$, agrupamos todas sus derivadas parciales en la matriz jacobiana

$$
J_f(x_0) = \begin{bmatrix}
\frac{\partial f_1}{\partial x_1}(x_0) & \dots & \frac{\partial f_1}{\partial x_n}(x_0) \\
\vdots & \ddots & \vdots \\
\frac{\partial f_m}{\partial x_1}(x_0) & \dots & \frac{\partial f_m}{\partial x_n}(x_0)
\end{bmatrix},
$$

es decir $(J_f(x_0))_{ij} = \frac{\partial f_i}{\partial x_j}(x_0)$, que es de tamaño $m \times n$.

> **Nota**
> Cuando $m = 1$, la jacobiana es precisamente el gradiente escrito como vector fila (es decir, transpuesto[^1]).

[^1]: ¡Aunque depende de la convención usada!

Cálculo para Ciencia de Datos
(IMT2220)
Ayudantía 4

### Regla de la Cadena

Finalmente, si

$f: \mathbb{R}^n \to \mathbb{R}^m$ es diferenciable en $x_0$

y

$g: \mathbb{R}^m \to \mathbb{R}^p$ es diferenciable en $f(x_0)$,

entonces $h = g \circ f$ es diferenciable en $x_0$ y su jacobiana se obtiene mediante la **regla de la cadena**:

$$
J_h(x_0) = J_g(f(x_0)) J_f(x_0),
$$

un producto de matrices cuyas dimensiones concuerdan: $(p \times m)(m \times n) = (p \times n)$.

> **Nota**
> Que $J_h$ sea de $p \times n$ es justamente lo que se desea, pues $h : \mathbb{R}^n \to \mathbb{R}^p$ (¿por qué?)

Cálculo para Ciencia de Datos
(IMT2220)
Ayudantía 4

## II. Ejercicios

### Problema 1

Calcule el gradiente de las siguientes funciones en el punto indicado.

(a) $f(x,y) = x^2y + \sin(xy)$, en $(x_0, y_0) = (0, \pi)$.
(b) $f(x, y, z) = xe^{yz} + z^2 \ln(x)$, en $(x_0, y_0, z_0) = (1, 0, 2)$.
(c) $f(x, y) = \arctan(\frac{y}{x})$, con $x \neq 0$, en $(x_0, y_0) = (1, 1)$.

### Problema 2

(a) Sea $f(x,y) = x^2 - xy$. Usando directamente la definición como límite, calcule la derivada direccional de $f$ en $(1, 2)$ en la dirección unitaria $u = (\frac{3}{5}, \frac{4}{5})$.
(b) Sea $f(x, y, z) = xy + yz^2$. Calcule la derivada direccional de $f$ en el punto $(1, -1, 2)$ en la dirección del vector $v = (1, 2, 2)$, usando la fórmula del gradiente.

### Problema 3

Sea $f(x, y) = x^2e^y - y^3$.

(a) Encuentre la dirección de máximo crecimiento de $f$ en el punto $(2,0)$ y la tasa de crecimiento en dicha dirección.
(b) Encuentre todas las direcciones unitarias $u$ tales que $D_u f(2,0) = 0$.
(c) Considere ahora $g(x, y) = x^2 + ay^2$, con $a \in \mathbb{R}$. Determine el valor de $a$ para el cual la derivada direccional de $g$ en el punto $(1, 1)$, en la dirección $u = (\frac{1}{\sqrt{2}}, \frac{1}{\sqrt{2}})$, es igual a $3\sqrt{2}$.

### Problema 4

Calcule la matriz jacobiana de las siguientes funciones vectoriales, y evalúela en el punto indicado.

(a) $F : \mathbb{R}^2 \to \mathbb{R}^3$, $F(x, y) = (x^2y, e^{x-y}, x + y^3)$, en $(1, 1)$.
(b) $G : \mathbb{R}^3 \to \mathbb{R}^2$, $G(x, y, z) = (xy + z, x - yz^2)$, en $(1, 0, -1)$.

### Problema 5

Sean $f : \mathbb{R}^2 \to \mathbb{R}^2$ y $g : \mathbb{R}^2 \to \mathbb{R}^2$ dadas por

$f(x,y) = (xy, x + y^2)$, $g(u, v) = (u^2 - v, uv)$.

Sea $h = g \circ f$. Usando la regla de la cadena, calcule $J_h(1, 1)$.

### Problema Propuesto

(a) Sea $f(x,y) = x^2 + y^2$. En el punto $(3, 4)$, se sabe que la derivada direccional de $f$ en cierta dirección unitaria $u$ vale $D_u f(3, 4) = -5$. Determine el ángulo $\theta$ entre $u$ y $\nabla f(3,4)$.
(b) Considere las funciones

    $f : \mathbb{R}^2 \to \mathbb{R}^2$, $f(x, y) = (x + y, xy)$,
    $g : \mathbb{R}^2 \to \mathbb{R}^2$, $g(u, v) = (u^2, v - u)$,
    $k : \mathbb{R}^2 \to \mathbb{R}$, $k(p,q) = pq^2$.

    Sea $h = k \circ g \circ f : \mathbb{R}^2 \to \mathbb{R}$. Usando la regla de la cadena (extendida a tres funciones), calcule $\nabla h(1, 2)$, es decir $J_h(1, 2)$ escrito como vector gradiente.

    **Pista**: La regla de la cadena se extiende a composiciones de más de dos funciones: si $h = k \circ g \circ f$, entonces

    $$
    J_h(x_0) = J_k(g(f(x_0))) J_g(f(x_0)) J_f(x_0).
    $$
