Cálculo para Ciencia de Datos
(IMT2220)
Ayudantía 5

# Ayudantía 5

## I. Resumen de Contenido

### Regla de la Cadena

Recordemos las tres formas equivalentes de la regla de la cadena vistas en clases, para $f : \mathbb{R}^n \to \mathbb{R}^m$ diferenciable en $x_0$ y $g : \mathbb{R}^m \to \mathbb{R}^p$ diferenciable en $f(x_0)$, con $h = g \circ f$:

*   **Forma matricial:**
    $$J_h(x_0) = J_g(f(x_0)) J_f(x_0).$$
*   **Forma coordenada:** si $x = (x_1, ..., x_n)$, $y = (y_1, ..., y_m)$ son las variables de $f$ y $g$ respectivamente,
    $$\frac{\partial h_i}{\partial x_j}(x_0) = \sum_{k=1}^m \frac{\partial g_i}{\partial y_k}(f(x_0)) \frac{\partial f_k}{\partial x_j}(x_0).$$
*   **Regla del árbol computacional:** si $z = g(u_1, ..., u_m)$ y $u_k = f_k(x_1, ..., x_n)$, entonces
    $$\frac{\partial z}{\partial x_j} = \sum_{k=1}^m \frac{\partial z}{\partial u_k} \frac{\partial u_k}{\partial x_j},$$
    es decir, se multiplica a lo largo de cada camino en el árbol de dependencias y se suma sobre todos los caminos que llegan desde $x_j$ hasta $z$.

---

Cálculo para Ciencia de Datos
(IMT2220)
Ayudantía 5

## II. Ejercicios

### Problema 1

Sea $f : \mathbb{R}^2 \to \mathbb{R}$ una función cuyas derivadas parciales de primer y segundo orden existen y son continuas en $\mathbb{R}^2$, y que satisface la ecuación de Laplace
$$\frac{\partial^2 f}{\partial x^2}(x, y) + \frac{\partial^2 f}{\partial y^2}(x, y) = 0 \quad \text{para todo } (x, y).$$
Se define, para $s > 0$ y $t \in \mathbb{R}$, la función $u : (0, \infty) \times \mathbb{R} \to \mathbb{R}$ dada por
$$u(s,t) = f(s \cos t, s \sin t).$$

**Muestre que**
$$s^2 \frac{\partial^2 u}{\partial s^2}(s,t) + s \frac{\partial u}{\partial s}(s,t) + \frac{\partial^2 u}{\partial t^2}(s,t) = 0.$$
**Pista:** Utilice el teorema de Clairaut, que indica que, si las derivadas cruzadas de una función $f$ con valores reales son continuas, es decir, si $f_{xy}$ y $f_{yx}$ son continuas, entonces $f_{xy} = f_{yx}$.

### Problema 2

En el siguiente problema estudiamos una aplicación a las redes neuronales.
Considere el siguiente problema. Tiene un conjunto de valores $x_1, ..., x_n \in \mathbb{R}^1$ y valores asociados a cada uno (por lo general llamados valores objetivos), $y_1, ..., y_n \in \mathbb{R}$, respectivamente. A estos pares $\{(x_i, y_i)\}_{i=1}^n$ se les suele llamar ejemplos. Con esto, quiere construir un modelo que aprenda de los datos de modo que, si usted se presenta con algún valor $x \in \mathbb{R}^1$ (que no necesariamente es uno de aquellos con los que usted le entrenó), este le retorne el valor objetivo correcto (o un valor cercano). Este problema se suele resolver usando el concepto de *redes neuronales*, ajustando sus parámetros.
Consideremos un caso más pequeño ($l = 2$). Sea $x = (x_1, x_2) \in \mathbb{R}^2$ junto a $y \in \mathbb{R}$ nuestro único ejemplo y considere la siguiente red neuronal:

*   Una capa oculta de dos neuronas.
*   Una salida escalar $\hat{y} \in \mathbb{R}$.

<!-- The image "Figura 1: Ilustración de la red neuronal del Problema 2." is not transcribed as it's an image. -->

Figura 1: Ilustración de la red neuronal del Problema 2.¹

[^1]: Para generar esta ilustración se usó Inteligencia Artificial (Gemini 3.1 Pro).

---

Cálculo para Ciencia de Datos
(IMT2220)
Ayudantía 5

La red tiene los parámetros $W_1, b_1, W_2, b_2$ y está dada por
\begin{align*} z &= (z_1, z_2) = W_1 x + b_1 \in \mathbb{R}^2, \\ a &= \varphi(z) \in \mathbb{R}^2, \\ \hat{y} &= w_2 \cdot a + b_2 \in \mathbb{R}, \end{align*}
donde:
*   $W_1 \in \mathbb{R}^{2 \times 2}$.
*   $b_1 \in \mathbb{R}^2$.
*   $W_2 \in \mathbb{R}^2$.
*   $b_2 \in \mathbb{R}$.
*   $\varphi$ es la sigmoide
    $$\Phi_1(z) = \frac{1}{1 + e^{-z}}$$
    aplicada coordenada a coordenada, es decir, $\varphi(z) = (\varphi_1(z_1), \varphi_2(z_2))$.

Ya fijado nuestro $x$ y su valor objetivo $y \in \mathbb{R}$, la pérdida es
$$L(y) = \frac{1}{2} (\hat{y} - y)^2.$$

(a) Identifique la composición $L = (\text{Pérdida}) \circ (\text{Salida } \hat{y}) \circ \varphi \circ (\text{Capa oculta})$, indicando el dominio y codominio (dimensiones) de cada etapa, y las dimensiones de las jacobianas correspondientes.

(b) Usando la regla de la cadena matricial, $D(g \circ f)(x) = Dg(f(x))Df(x)$ (note que si $h(x) = (g \circ f)(x)$, entonces $Dh(x) = J_g(f(x))J_f(x))$, muestre que
$$DL(a) = (\hat{y} - y) w_2^T \in \mathbb{R}^{1 \times 2},$$
$$DL(z) = (\hat{y} - y) w_2^T \begin{pmatrix} \partial \varphi_1/\partial z_1 & 0 \\ 0 & \partial \varphi_2/\partial z_2 \end{pmatrix} \in \mathbb{R}^{1 \times 2}.$$
Por consiguiente, al aplicar $\nabla L = DL^T$, muestre que
$$\nabla_a L = (\hat{y} - y)W_2 \in \mathbb{R}^{2 \times 1},$$
$$\nabla_z L = (\hat{y} - y) \begin{pmatrix} \partial \varphi_1/\partial z_1 & 0 \\ 0 & \partial \varphi_2/\partial z_2 \end{pmatrix} W_2 \in \mathbb{R}^{2 \times 1},$$
$$\nabla_{W_1} L = (\nabla_z L)x^T \quad (\leftarrow \text{¡Propuesto!})$$
$$\nabla_{b_1} L = \nabla_z L$$

(c) Sean $x = (1, -1)$,
$$W_1 = \begin{pmatrix} 1 & 2 \\ -1 & 1 \end{pmatrix}, \quad b_1 = \begin{pmatrix} 0 \\ 1 \end{pmatrix}, \quad W_2 = \begin{pmatrix} 2 \\ -1 \end{pmatrix}, \quad b_2 = 0.5, \quad y = 1.$$
Calcule numéricamente (con al menos 4 decimales) el *forward pass* (es decir, $z, a, \hat{y}$ y $L$ evaluados en $x$) y luego, usando las fórmulas de (b), calcule todos los gradientes $\nabla_{W_1} L, \nabla_{b_1} L, \nabla_{W_2} L, \nabla_{b_2} L$.
