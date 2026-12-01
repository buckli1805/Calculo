# Ayudantía 4

## I. Resumen de Contenido

### Gradiente y Derivada Direccional

Sea $f: \mathbb{R}^n \to \mathbb{R}$ una función escalar cuyas derivadas parciales existen en un punto $x_0 \in \mathbb{R}^n$. Definimos el gradiente de $f$ en $x_0$ como el vector columna

$$
\nabla f(x_0) = \begin{bmatrix} \frac{\partial f}{\partial x_1}(x_0) \\ \vdots \\ \frac{\partial f}{\partial x_n}(x_0) \end{bmatrix}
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
    u_{max} = \frac{\nabla f(x_0)}{||\nabla f(x_0)||},
    $$
    y allí $D_{u_{max}} f(x_0) = ||\nabla f(x_0)||$ (¿por qué?).
*   La dirección de máximo descenso es
    $$
    u_{min} = -\frac{\nabla f(x_0)}{||\nabla f(x_0)||},
    $$
    con $D_{u_{min}} f(x_0) = -||\nabla f(x_0)||$.
*   Si $u$ es ortogonal a $\nabla f(x_0)$, entonces $D_u f(x_0) = 0$.

### Matriz Jacobiana

Para una función vectorial $f: \mathbb{R}^n \to \mathbb{R}^m$, con funciones componentes $f_1, ..., f_m$, agrupamos todas sus derivadas parciales en la matriz jacobiana

$$
J_f(x_0) = \begin{bmatrix} \frac{\partial f_1}{\partial x_1}(x_0) & \dots & \frac{\partial f_1}{\partial x_n}(x_0) \\ \vdots & \ddots & \vdots \\ \frac{\partial f_m}{\partial x_1}(x_0) & \dots & \frac{\partial f_m}{\partial x_n}(x_0) \end{bmatrix},
$$

es decir $(J_f(x_0))_{ij} = \frac{\partial f_i}{\partial x_j}(x_0),$
que es de tamaño $m \times n$.

**Nota**
Cuando $m = 1$, la jacobiana es precisamente el gradiente escrito como vector fila (es decir, transpuesto¹).

---
¹¡Aunque depende de la convención usada!

### Regla de la Cadena

Finalmente, si

$f: \mathbb{R}^n \to \mathbb{R}^m$ es diferenciable en $x_0$

y

$g: \mathbb{R}^m \to \mathbb{R}^p$ es diferenciable en $f(x_0),$

entonces $h = g \circ f$ es diferenciable en $x_0$ y su jacobiana se obtiene mediante la **regla de la cadena**:

$$
J_h(x_0) = J_g(f(x_0)) J_f(x_0),
$$

un producto de matrices cuyas dimensiones concuerdan: $(p \times m)(m \times n) = (p \times n)$.

**Nota**
Que $J_h$ sea de $p \times n$ es justamente lo que se desea, pues $h: \mathbb{R}^n \to \mathbb{R}^p$ (¿por qué?)

## II. Ejercicios

### Problema 1

Calcule el gradiente de las siguientes funciones en el punto indicado.
(a) $f(x,y) = x^2y + \sin(xy)$, en $(x_0, y_0) = (0, \pi)$.
(b) $f(x, y, z) = xe^{yz} + z^2 \ln(x)$, en $(x_0, y_0, z_0) = (1, 0, 2)$.
(c) $f(x, y) = \arctan(\frac{y}{x})$, con $x \neq 0$, en $(x_0, y_0) = (1, 1)$.

**Solución**

(a) Calculamos las derivadas parciales:
$$
f_x(x,y) = 2xy + y \cos(xy), \quad f_y(x, y) = x^2 + x \cos(xy)
$$
Evaluando en $(0, \pi)$ (recordando $\cos(0) = 1$):
$$
f_x(0, \pi) = 0 + \pi \cdot 1 = \pi, \quad f_y(0, \pi) = 0 + 0 = 0
$$
Por lo tanto,
$$
\nabla f(0, \pi) = \begin{bmatrix} \pi \\ 0 \end{bmatrix}
$$

(b) Derivamos respecto a cada variable (regla del producto en $f_y$ y en $f_z$):
$$
f_x(x, y, z) = e^{yz} + \frac{z^2}{x}, \quad f_y(x, y, z) = xze^{yz}, \quad f_z(x, y, z) = xye^{yz} + 2z \ln(x)
$$
Evaluando en $(1,0, 2)$ (recordando $e^0 = 1$ y $\ln 1 = 0$):
$$
f_x(1,0,2) = 1 + \frac{4}{1} = 5, \quad f_y(1,0,2) = 1 \cdot 2 \cdot 1 = 2, \quad f_z(1,0,2) = 0 + 4 \cdot 0 = 0
$$
Por lo tanto,
$$
\nabla f(1,0,2) = \begin{bmatrix} 5 \\ 2 \\ 0 \end{bmatrix}
$$

(c) Usamos la regla de la cadena para arctan, sabiendo que $\frac{d}{dt} \arctan(t) = \frac{1}{1+t^2}$:
$$
f_x(x,y) = \frac{1}{1+(\frac{y}{x})^2} \cdot (-\frac{y}{x^2}) = -\frac{y}{x^2+y^2}, \quad f_y(x, y) = \frac{1}{1+(\frac{y}{x})^2} \cdot \frac{1}{x} = \frac{x}{x^2+y^2}
$$
Evaluando en $(1,1)$:
$$
f_x(1,1) = -\frac{1}{2}, \quad f_y(1,1) = \frac{1}{2}
$$
Por lo tanto,
$$
\nabla f(1, 1) = \begin{bmatrix} -\frac{1}{2} \\ \frac{1}{2} \end{bmatrix}
$$

### Problema 2

(a) Sea $f(x, y) = x^2 - xy$. Usando directamente la definición como límite, calcule la derivada direccional de $f$ en $(1, 2)$ en la dirección unitaria $u = (\frac{3}{5}, \frac{4}{5})$.
(b) Sea $f(x, y, z) = xy + yz^2$. Calcule la derivada direccional de $f$ en el punto $(1,-1,2)$ en la dirección del vector $v = (1, 2, 2)$, usando la fórmula del gradiente.

**Solución**

(a) Por definición,
$$
D_u f(1, 2) = \lim_{t \to 0} \frac{f(1 + \frac{3}{5}t, 2 + \frac{4}{5}t) - f(1, 2)}{t}
$$
Calculamos $f(1 + \frac{3}{5}t, 2 + \frac{4}{5}t)$:
$$
(1+\frac{3}{5}t)^2 - (1+\frac{3}{5}t)(2+\frac{4}{5}t) = 1+\frac{6}{5}t+\frac{9t^2}{25} - (2+\frac{4}{5}t+\frac{6}{5}t+\frac{12t^2}{25}) = 1+\frac{6}{5}t+\frac{9t^2}{25} - 2-\frac{10}{5}t-\frac{12t^2}{25} = -1 - \frac{4}{5}t - \frac{3t^2}{25}
$$
Como $f(1, 2) = 1 - 2 = -1$, se obtiene
$$
D_u f(1, 2) = \lim_{t \to 0} \frac{-1 - \frac{4}{5}t - \frac{3t^2}{25} - (-1)}{t} = \lim_{t \to 0} (-\frac{4}{5} - \frac{3t}{25}) = -\frac{4}{5}
$$
(Como verificación: $\nabla f(x, y) = (2x - y, -x)$, luego $\nabla f(1,2) = (0,-1)$ y $D_u f(1,2) = (0,-1) \cdot (\frac{3}{5}, \frac{4}{5}) = -\frac{4}{5}$, coincidiendo con lo obtenido.)

(b) Primero normalizamos $v$: como $||v|| = \sqrt{1^2 + 2^2 + 2^2} = 3$, la dirección unitaria es $u = (\frac{1}{3}, \frac{2}{3}, \frac{2}{3})$.
Calculamos el gradiente:
$$
\nabla f(x, y, z) = (y, x + z^2, 2yz)
$$
Evaluando en $(1, -1, 2)$:
$$
\nabla f(1, -1, 2) = (-1, 5, -4)
$$
Finalmente,
$$
D_u f(1, -1, 2) = \nabla f(1, -1, 2) \cdot u = (-1)(\frac{1}{3}) + 5(\frac{2}{3}) + (-4)(\frac{2}{3}) = -\frac{1}{3} + \frac{10}{3} - \frac{8}{3} = \frac{1}{3}
$$

### Problema 3

Sea $f(x, y) = x^2e^y - y^3$.
(a) Encuentre la dirección de máximo crecimiento de $f$ en el punto $(2,0)$ y la tasa de crecimiento en dicha dirección.
(b) Encuentre todas las direcciones unitarias $u$ tales que $D_u f(2, 0) = 0$.
(c) Considere ahora $g(x, y) = x^2 + ay^2$, con $a \in \mathbb{R}$. Determine el valor de $a$ para el cual la derivada direccional de $g$ en el punto $(1, 1)$, en la dirección $u = (\frac{1}{\sqrt{2}}, \frac{1}{\sqrt{2}})$, es igual a $3\sqrt{2}$.

**Solución**

(a) Calculamos el gradiente:
$$
\nabla f(x,y) = (2xe^y, x^2e^y - 3y^2)
$$
Evaluando en $(2,0)$ (con $e^0 = 1$):
$$
\nabla f(2,0) = (4, 4)
$$
La dirección de máximo crecimiento es la del gradiente normalizado. Como $||(4, 4)|| = 4\sqrt{2}$:
$$
u_{max} = \frac{(4,4)}{4\sqrt{2}} = (\frac{1}{\sqrt{2}}, \frac{1}{\sqrt{2}})
$$
y la tasa de crecimiento en esa dirección es $D_{u_{max}} f(2, 0) = ||\nabla f(2,0)|| = 4\sqrt{2}$.

(b) Las direcciones donde la derivada direccional se anula son exactamente las ortogonales al gradiente $\nabla f(2, 0) = (4, 4)$, que apunta en la dirección $(1, 1)$. Los vectores unitarios ortogonales a $(1, 1)$ son
$$
u = \pm (\frac{1}{\sqrt{2}}, -\frac{1}{\sqrt{2}})
$$

(c) Calculamos el gradiente de $g$:
$$
\nabla g(x, y) = (2x, 2ay)
$$
Evaluando en $(1,1)$: $\nabla g(1, 1) = (2, 2a)$.
Usando la fórmula $D_u g(1, 1) = \nabla g(1,1) \cdot u$:
$$
D_u g(1,1) = 2 \cdot \frac{1}{\sqrt{2}} + 2a \cdot \frac{1}{\sqrt{2}} = \frac{2+2a}{\sqrt{2}}
$$
Igualando a $3\sqrt{2}$:
$$
\frac{2+2a}{\sqrt{2}} = 3\sqrt{2} \implies 2 + 2a = 3\sqrt{2} \cdot \sqrt{2} = 6 \implies a = 2
$$

### Problema 4

Calcule la matriz jacobiana de las siguientes funciones vectoriales, y evalúela en el punto indicado.
(a) $F: \mathbb{R}^2 \to \mathbb{R}^3$, $F(x,y) = (x^2y, e^{x-y}, x + y^3)$, en $(1, 1)$.
(b) $G: \mathbb{R}^3 \to \mathbb{R}^2$, $G(x, y, z) = (xy + z, x - yz^2)$, en $(1, 0, -1)$.

**Solución**

(a) Derivando cada componente respecto a $x$ y $y$:
$$
J_F(x, y) = \begin{bmatrix} 2xy & x^2 \\ e^{x-y} & -e^{x-y} \\ 1 & 3y^2 \end{bmatrix}
$$
Evaluando en $(1, 1)$ (con $e^0 = 1$):
$$
J_F(1,1) = \begin{bmatrix} 2 & 1 \\ 1 & -1 \\ 1 & 3 \end{bmatrix}
$$

(b) Derivando cada componente respecto a $x, y$ y $z$:
$$
J_G(x, y, z) = \begin{bmatrix} y & x & 1 \\ 1 & -z^2 & -2yz \end{bmatrix}
$$
Evaluando en $(1,0,-1)$:
$$
J_G(1,0,-1) = \begin{bmatrix} 0 & 1 & 1 \\ 1 & -1 & 0 \end{bmatrix}
$$

### Problema 5

Sean $f: \mathbb{R}^2 \to \mathbb{R}^2$ y $g: \mathbb{R}^2 \to \mathbb{R}^2$ dadas por
$$
f(x,y) = (xy, x + y^2), \quad g(u, v) = (u^2 - v, uv).
$$
Sea $h = g \circ f$. Usando la regla de la cadena, calcule $J_h(1, 1)$.

**Solución**

Primero calculamos las jacobianas de $f$ y de $g$ por separado:
$$
J_f(x,y) = \begin{bmatrix} y & x \\ 1 & 2y \end{bmatrix}, \quad J_g(u,v) = \begin{bmatrix} 2u & -1 \\ v & u \end{bmatrix}
$$
Evaluamos $J_f$ en $(1,1)$:
$$
J_f(1, 1) = \begin{bmatrix} 1 & 1 \\ 1 & 2 \end{bmatrix}
$$
Necesitamos $J_g$ evaluada en $f(1, 1)$. Calculamos
$$
f(1, 1) = (1 \cdot 1, 1 + 1^2) = (1, 2)
$$
por lo que $(u, v) = (1, 2)$, y
$$
J_g(1,2) = \begin{bmatrix} 2 & -1 \\ 2 & 1 \end{bmatrix}
$$
Por la regla de la cadena, $J_h(1, 1) = J_g(f(1,1)) J_f(1,1)$:
$$
J_h(1, 1) = \begin{bmatrix} 2 & -1 \\ 2 & 1 \end{bmatrix} \begin{bmatrix} 1 & 1 \\ 1 & 2 \end{bmatrix} = \begin{bmatrix} 2 \cdot 1 + (-1) \cdot 1 & 2 \cdot 1 + (-1) \cdot 2 \\ 2 \cdot 1 + 1 \cdot 1 & 2 \cdot 1 + 1 \cdot 2 \end{bmatrix} = \begin{bmatrix} 1 & 0 \\ 3 & 4 \end{bmatrix}
$$
Verificación directa: como $h(x,y) = g(f(x,y)) = ((xy)^2 - (x + y^2), xy(x + y^2))$, derivando componente a componente se recuperan exactamente las mismas cuatro entradas al evaluar en $(1,1)$.

### Problema Propuesto

(a) Sea $f(x,y) = x^2 + y^2$. En el punto $(3,4)$, se sabe que la derivada direccional de $f$ en cierta dirección unitaria $u$ vale $D_u f(3, 4) = -5$. Determine el ángulo $\theta$ entre $u$ y $\nabla f(3,4)$.
(b) Considere las funciones
$$
f: \mathbb{R}^2 \to \mathbb{R}^2, \quad f(x, y) = (x + y, xy),
$$
$$
g: \mathbb{R}^2 \to \mathbb{R}^2, \quad g(u, v) = (u^2, v-u),
$$
$$
k: \mathbb{R}^2 \to \mathbb{R}, \quad k(p,q) = pq^2.
$$
Sea $h = k \circ g \circ f: \mathbb{R}^2 \to \mathbb{R}$. Usando la regla de la cadena (extendida a tres funciones), calcule $\nabla h(1, 2)$, es decir $J_h(1, 2)$ escrito como vector gradiente.
Pista: La regla de la cadena se extiende a composiciones de más de dos funciones: si $h = k \circ g \circ f$, entonces
$$
J_h(x_0) = J_k(g(f(x_0))) J_g(f(x_0)) J_f(x_0).
$$
