# Ayudantía 5

## I. Resumen de Contenido

### Regla de la Cadena

Recordemos las tres formas equivalentes de la regla de la cadena vistas en clases, para $f : \mathbb{R}^n \to \mathbb{R}^m$ diferenciable en $\mathbf{x}_0$ y $g : \mathbb{R}^m \to \mathbb{R}^p$ diferenciable en $f(\mathbf{x}_0)$, con $h = g \circ f$:

*   **Forma matricial:**
    $$J_h(\mathbf{x}_0) = J_g(f(\mathbf{x}_0)) J_f(\mathbf{x}_0).$$
*   **Forma coordenada:** si $\mathbf{x} = (x_1, ..., x_n)$, $\mathbf{y} = (y_1, ..., y_m)$ son las variables de $f$ y $g$ respectivamente,
    $$\frac{\partial h_i}{\partial x_j}(\mathbf{x}_0) = \sum_{k=1}^m \frac{\partial g_i}{\partial y_k}(f(\mathbf{x}_0)) \frac{\partial f_k}{\partial x_j}(\mathbf{x}_0).$$
*   **Regla del árbol computacional:** si $z = g(u_1, ..., u_m)$ y $u_k = f_k(x_1, ..., x_n)$, entonces
    $$\frac{\partial z}{\partial x_j} = \sum_{k=1}^m \frac{\partial z}{\partial u_k} \frac{\partial u_k}{\partial x_j},$$
    es decir, se multiplica a lo largo de cada camino en el árbol de dependencias y se suma sobre todos los caminos que llegan desde $x_j$ hasta $z$.

## II. Ejercicios

### Problema 1

Sea $f: \mathbb{R}^2 \to \mathbb{R}$ una función cuyas derivadas parciales de primer y segundo orden existen y son continuas en $\mathbb{R}^2$, y que satisface la ecuación de Laplace
$$\frac{\partial^2 f}{\partial x^2}(x, y) + \frac{\partial^2 f}{\partial y^2}(x, y) = 0 \quad \text{para todo } (x, y).$$
Se define, para $s > 0$ y $t \in \mathbb{R}$, la función $u : (0, \infty) \times \mathbb{R} \to \mathbb{R}$ dada por
$$u(s,t) = f(s \cos t, s \sin t).$$
Muestre que
$$s^2 \frac{\partial^2 u}{\partial s^2}(s,t) + s \frac{\partial u}{\partial s}(s,t) + \frac{\partial^2 u}{\partial t^2}(s,t) = 0.$$
**Pista:** Utilice el teorema de Clairaut, que indica que, si las derivadas cruzadas de una función $f$ con valores reales son continuas, es decir, si $f_{xy}$ y $f_{yx}$ son continuas, entonces $f_{xy} = f_{yx}$.

**Solución**

Escribimos $x = s \cos t$, $y = s \sin t$, de modo que
$$\frac{\partial x}{\partial s} = \cos t, \quad \frac{\partial x}{\partial t} = -s \sin t, \quad \frac{\partial y}{\partial s} = \sin t, \quad \frac{\partial y}{\partial t} = s \cos t.$$

**Primeras derivadas.** Por la regla de la cadena,
$$u_s = f_x \cos t + f_y \sin t,$$
$$u_t = f_x(-s \sin t) + f_y(s \cos t) = s(-f_x \sin t + f_y \cos t).$$

**Segunda derivada respecto a $s$.** Derivando $u_s$ otra vez respecto a $s$ (con $t$ fijo), y usando que $f_x, f_y$ también dependen de $(x, y)$:
$$u_{ss} = (f_{xx} \cos t + f_{xy} \sin t) \cos t + (f_{yx} \cos t + f_{yy} \sin t) \sin t$$
$$= f_{xx} \cos^2 t + 2f_{xy} \sin t \cos t + f_{yy} \sin^2 t,$$
donde usamos $f_{xy} = f_{yx}$ (*¡Teorema de Clairaut!*).

**Segunda derivada respecto a $t$.** Derivando $u_t = s(-f_x \sin t + f_y \cos t)$ respecto a $t$:
$$u_{tt} = s[-(f_{xx}(-s \sin t) + f_{xy}(s \cos t)) \sin t$$
$$-f_x \cos t + (f_{yx}(-s \sin t) + f_{yy}(s \cos t)) \cos t - f_y \sin t]$$

**Simplificando** (agrupando los términos con $s$ y los que no):
$$u_{tt} = s^2 [f_{xx} \sin^2 t - 2f_{xy} \sin t \cos t + f_{yy} \cos^2 t] - s(f_x \cos t + f_y \sin t).$$

**Si recordamos** que $f_x \cos t + f_y \sin t = u_s$, obtenemos
$$u_{tt} = s^2 [f_{xx} \sin^2 t - 2f_{xy} \sin t \cos t + f_{yy} \cos^2 t] - s u_s.$$

**Combinar.** Multiplicando $u_{ss}$ por $s^2$ y sumando $u_{tt}$:
$$s^2 u_{ss} + u_{tt} = s^2 [f_{xx} (\cos^2 t + \sin^2 t) + f_{yy}(\sin^2 t + \cos^2 t)] - s u_s$$
$$= s^2(f_{xx}+f_{yy}) - s u_s,$$
pues los términos con $f_{xy}$ se cancelan. Por lo tanto,
$$s^2 u_{ss} + s u_s + u_{tt} = s^2(f_{xx}+f_{yy}).$$

Como $f$ satisface la ecuación de Laplace, $f_{xx} + f_{yy} = 0$ en todo punto, y concluimos
$$s^2 \frac{\partial^2 u}{\partial s^2} + s \frac{\partial u}{\partial s} + \frac{\partial^2 u}{\partial t^2} = 0,$$
como se quería demostrar.

### Problema 2

En el siguiente problema estudiamos una aplicación a las redes neuronales.

Considere el siguiente problema. Tiene un conjunto de valores $x_1, ..., x_n \in \mathbb{R}^1$ y valores asociados a cada uno (por lo general llamados *valores objetivos*), $y_1, ..., y_n \in \mathbb{R}$, respectivamente. A estos pares $\{(x_j, y_j)\}_{j=1}^n$ se les suele llamar *ejemplos*. Con esto, quiere construir un modelo que aprenda de los datos de modo que, si usted se presenta con algún valor $x \in \mathbb{R}^1$ (que no necesariamente es uno de aquellos con los que usted le entrenó), este le retorne el valor objetivo correcto (o un valor cercano). Este problema se suele resolver usando el concepto de *redes neuronales*, ajustando sus parámetros.

Consideremos un caso más pequeño ($n=2$). Sea $\mathbf{x} = (x_1, x_2) \in \mathbb{R}^2$ junto a $y \in \mathbb{R}$ nuestro único ejemplo y considere la siguiente red neuronal:

*   Una capa oculta de dos neuronas.
*   Una salida escalar $\hat{y} \in \mathbb{R}$.

Figura 1: Ilustración de la red neuronal del Problema 2.¹

La red tiene los parámetros $\mathbf{W}_1, \mathbf{b}_1, \mathbf{w}_2, b_2$ y está dada por
$$\mathbf{z} = (z_1, z_2) = \mathbf{W}_1 \mathbf{x} + \mathbf{b}_1 \in \mathbb{R}^2,$$
$$\mathbf{a} = \phi(\mathbf{z}) \in \mathbb{R}^2,$$
$$\hat{y} = \mathbf{w}_2 \cdot \mathbf{a} + b_2 \in \mathbb{R},$$
donde:
*   $\mathbf{W}_1 \in \mathbb{R}^{2 \times 2}$.
*   $\mathbf{b}_1 \in \mathbb{R}^2$.
*   $\mathbf{w}_2 \in \mathbb{R}^2$.
*   $b_2 \in \mathbb{R}$.
*   $\phi$ es la sigmoide
    $$\phi_1(z) = \frac{1}{1+e^{-z}}$$

---
¹Para generar esta ilustración se usó Inteligencia Artificial (Gemini 3.1 Pro).
---

aplicada coordenada a coordenada, es decir, $\phi(\mathbf{z}) = (\phi_1(z_1), \phi_2(z_2))$.

Ya fijado nuestro $\mathbf{x}$ y su valor objetivo $y \in \mathbb{R}$, la pérdida es
$$L(\hat{y}) = \frac{1}{2}(\hat{y}-y)^2.$$

(a) Identifique la composición $L = (\text{Pérdida}) \circ (\text{Salida } \hat{y}) \circ \phi \circ (\text{Capa oculta})$, indicando el dominio y codominio (dimensiones) de cada etapa, y las dimensiones de las jacobianas correspondientes.
(b) Usando la regla de la cadena matricial, $D(g \circ f)(\mathbf{x}) = Dg(f(\mathbf{x}))Df(\mathbf{x})$ (note que si $h(\mathbf{x}) = (g \circ f)(\mathbf{x})$, entonces $Dh(\mathbf{x}) = J_g(f(\mathbf{x}))J_f(\mathbf{x})$), muestre que
$$DL(\mathbf{a}) = (\hat{y} - y) \mathbf{w}_2^T \in \mathbb{R}^{1 \times 2},$$
$$DL(\mathbf{z}) = (\hat{y} - y) \mathbf{w}_2^T \begin{pmatrix} \phi_1'(z_1) & 0 \\ 0 & \phi_2'(z_2) \end{pmatrix} \in \mathbb{R}^{1 \times 2}.$$
Por consiguiente, al aplicar $\nabla L = DL^T$, muestre que
$$\nabla_{\mathbf{a}} L = (\hat{y} - y)\mathbf{w}_2 \in \mathbb{R}^{2 \times 1},$$
$$\nabla_{\mathbf{z}} L = (\hat{y} - y) \begin{pmatrix} \phi_1'(z_1) & 0 \\ 0 & \phi_2'(z_2) \end{pmatrix} \mathbf{w}_2 \in \mathbb{R}^{2 \times 1},$$
$$\nabla_{\mathbf{W}_1} L = (\nabla_{\mathbf{z}} L)\mathbf{x}^T \quad (\leftarrow \text{¡Propuesto!})$$
$$\nabla_{\mathbf{b}_1} L = \nabla_{\mathbf{z}} L$$

(c) Sean $\mathbf{x} = (1, -1)$,
$$\mathbf{W}_1 = \begin{pmatrix} 1 & 2 \\ -1 & 1 \end{pmatrix}, \quad \mathbf{b}_1 = \begin{pmatrix} 0 \\ 1 \end{pmatrix}, \quad \mathbf{w}_2 = \begin{pmatrix} 2 \\ -1 \end{pmatrix}, \quad b_2 = 0.5, \quad y = 1.$$
Calcule numéricamente (con al menos 4 decimales) el *forward pass* (es decir, $\mathbf{z}, \mathbf{a}, \hat{y}$ y $L$ evaluados en $\mathbf{x}$) y luego, usando las fórmulas de (b), calcule todos los gradientes $\nabla_{\mathbf{W}_1} L, \nabla_{\mathbf{b}_1} L, \nabla_{\mathbf{w}_2} L, \nabla_{b_2} L$.

**Solución**

(a) La composición es
$$\mathbb{R}^2 \xrightarrow{\text{Capa oculta}} \mathbb{R}^2 \xrightarrow{\phi} \mathbb{R}^2 \xrightarrow{\text{Salida}} \mathbb{R} \xrightarrow{\text{Pérdida}} \mathbb{R},$$
es decir,
$$\mathbf{x} \mapsto \mathbf{z} = \mathbf{W}_1 \mathbf{x} + \mathbf{b}_1 \mapsto \mathbf{a} = \phi(\mathbf{z}) \mapsto \hat{y} = \mathbf{w}_2^T \mathbf{a} + b_2 \mapsto L = \frac{1}{2}(\hat{y}-y)^2.$$
Denotemos por $\phi(z) = \frac{1}{1+e^{-z}}$ la sigmoide escalar, de modo que $\phi_1' = \phi_2' = \phi'$ y $\frac{\partial \phi_i}{\partial z_j} = \phi'(z_i)$.
Las jacobianas de cada etapa son:
*   $J_{\text{Capa oculta}}(\mathbf{x}) = \mathbf{W}_1 \in \mathbb{R}^{2 \times 2}$.
*   $J_{\phi}(\mathbf{z}) = \begin{pmatrix} \phi'(z_1) & 0 \\ 0 & \phi'(z_2) \end{pmatrix} \in \mathbb{R}^{2 \times 2}$, que es diagonal pues $\phi_i$ depende solo de $z_i$ (es decir, $\partial \phi_i / \partial z_j = 0$ si $i \neq j$).
*   $J_{\text{Salida}}(\mathbf{a}) = \mathbf{w}_2^T \in \mathbb{R}^{1 \times 2}$, pues la salida es afín en $\mathbf{a}$.
*   $J_{\text{Pérdida}}(\hat{y}) = \hat{y} - y \in \mathbb{R}^{1 \times 1}$.

Por la regla de la cadena,
$$J_L(\mathbf{x}) = J_{\text{Pérdida}}(\hat{y}) J_{\text{Salida}}(\mathbf{a}) J_{\phi}(\mathbf{z}) J_{\text{Capa oculta}}(\mathbf{x}) \in \mathbb{R}^{1 \times 2}.$$
$$1 \times 1 \quad 1 \times 2 \quad 2 \times 2 \quad 2 \times 2$$

(b) Aplicamos la regla de la cadena matricial de afuera hacia adentro (desde la pérdida hacia la entrada).

**Respecto a $\mathbf{a}$.** Como $L = \frac{1}{2}(\hat{y} - y)^2$ y $\hat{y} = \mathbf{w}_2^T \mathbf{a} + b_2$,
$$DL(\hat{y}) = \hat{y} - y \in \mathbb{R}^{1 \times 1}, \quad D\hat{y}(\mathbf{a}) = \mathbf{w}_2^T \in \mathbb{R}^{1 \times 2}.$$
Luego
$$DL(\mathbf{a}) = DL(\hat{y}) D\hat{y}(\mathbf{a}) = (\hat{y} - y) \mathbf{w}_2^T \in \mathbb{R}^{1 \times 2},$$
y trasponiendo, $\nabla_{\mathbf{a}} L = DL(\mathbf{a})^T = (\hat{y} - y) \mathbf{w}_2 \in \mathbb{R}^{2 \times 1}$.

**Respecto a $\mathbf{z}$.** Como $\mathbf{a} = \phi(\mathbf{z})$, por (a) se tiene $D\mathbf{a}(\mathbf{z}) = \text{diag}(\phi'(z_1), \phi'(z_2))$. Así,
$$DL(\mathbf{z}) = DL(\mathbf{a}) D\mathbf{a}(\mathbf{z}) = (\hat{y} - y) \mathbf{w}_2^T \begin{pmatrix} \phi'(z_1) & 0 \\ 0 & \phi'(z_2) \end{pmatrix} \in \mathbb{R}^{1 \times 2}.$$
Trasponiendo, y usando que $(AB)^T = B^T A^T$,
$$\nabla_{\mathbf{z}} L = DL(\mathbf{z})^T = \begin{pmatrix} \phi'(z_1) & 0 \\ 0 & \phi'(z_2) \end{pmatrix} \mathbf{w}_2 (\hat{y} - y) \in \mathbb{R}^{2 \times 1}.$$
Además, multiplicar un vector por una matriz diagonal equivale a multiplicarlo coordenada a coordenada (producto de Hadamard, $\odot$) por la diagonal:
$$\begin{pmatrix} d_1 & 0 \\ 0 & d_2 \end{pmatrix} \begin{pmatrix} v_1 \\ v_2 \end{pmatrix} = \begin{pmatrix} d_1 v_1 \\ d_2 v_2 \end{pmatrix} = \mathbf{d} \odot \mathbf{v},$$
por lo que también podemos escribir $\nabla_{\mathbf{z}} L = \nabla_{\mathbf{a}} L \odot \phi'(\mathbf{z})$, con $\phi'(\mathbf{z}) = (\phi'(z_1), \phi'(z_2))$. Esta forma es la más cómoda para calcular.

**Respecto a $\mathbf{b}_1$.** Como $\mathbf{z} = \mathbf{W}_1 \mathbf{x} + \mathbf{b}_1$, se tiene $D\mathbf{z}(\mathbf{b}_1) = I_2$, luego
$$DL(\mathbf{b}_1) = DL(\mathbf{z}) I_2 = DL(\mathbf{z}) \implies \nabla_{\mathbf{b}_1} L = \nabla_{\mathbf{z}} L.$$

**Respecto a $\mathbf{W}_1$.** (Propuesto) La fórmula $\nabla_{\mathbf{W}_1} L = (\nabla_{\mathbf{z}} L)\mathbf{x}^T$ se usará en (c).

**Respecto a $\mathbf{w}_2$ y $b_2$.** (Estos gradientes los usaremos más adelante.) Como $\hat{y} = \mathbf{w}_2^T \mathbf{a} + b_2 = \mathbf{a}^T \mathbf{w}_2 + b_2$, se tiene $D\hat{y}(\mathbf{w}_2) = \mathbf{a}^T$ y $D\hat{y}(b_2) = 1$, luego
$$\nabla_{\mathbf{w}_2} L = (\hat{y} - y) \mathbf{a}, \quad \nabla_{b_2} L = \hat{y} - y.$$

(c) **Forward pass.** Calculamos
$$\mathbf{z} = \mathbf{W}_1 \mathbf{x} + \mathbf{b}_1 = \begin{pmatrix} 1 & 2 \\ -1 & 1 \end{pmatrix} \begin{pmatrix} 1 \\ -1 \end{pmatrix} + \begin{pmatrix} 0 \\ 1 \end{pmatrix} = \begin{pmatrix} -1 \\ -2 \end{pmatrix} + \begin{pmatrix} 0 \\ 1 \end{pmatrix} = \begin{pmatrix} -1 \\ -1 \end{pmatrix}.$$
Como $\phi(-1) = \frac{1}{1+e^{-(-1)}} = \frac{1}{1+e} \approx 0.2689$,
$$\mathbf{a} = \phi(\mathbf{z}) \approx \begin{pmatrix} 0.2689 \\ 0.2689 \end{pmatrix}.$$
$$\hat{y} = \mathbf{w}_2^T \mathbf{a} + b_2 \approx \begin{pmatrix} 2 & -1 \end{pmatrix} \begin{pmatrix} 0.2689 \\ 0.2689 \end{pmatrix} + 0.5 = 2(0.2689) - 0.2689 + 0.5 = 0.7689.$$
$$L = \frac{1}{2}(\hat{y} - y)^2 = \frac{1}{2}(0.7689 - 1)^2 = \frac{1}{2}(-0.2311)^2 \approx 0.0267.$$

**Gradientes.** Tenemos $\hat{y} - y \approx -0.2311$. Para la derivada de la sigmoide, notemos que
$$\phi'(z) = \frac{e^{-z}}{(1+e^{-z})^2} = \frac{1}{1+e^{-z}} \cdot \frac{e^{-z}}{1+e^{-z}} = \phi(z)(1 - \phi(z)),$$
así que $\phi'(-1) \approx 0.2689 \cdot (1 - 0.2689) = 0.2689 \cdot 0.7311 \approx 0.1966$ en ambas coordenadas (pues $z_1 = z_2 = -1$).
Usando las fórmulas de (b),:
$$\nabla_{\mathbf{a}} L = (\hat{y} - y) \mathbf{w}_2 \approx -0.2311 \begin{pmatrix} 2 \\ -1 \end{pmatrix} = \begin{pmatrix} -0.4622 \\ 0.2311 \end{pmatrix}.$$
$$\nabla_{\mathbf{z}} L = (\hat{y} - y) \begin{pmatrix} \phi'(z_1) & 0 \\ 0 & \phi'(z_2) \end{pmatrix} \mathbf{w}_2 = \nabla_{\mathbf{a}} L \odot \phi'(\mathbf{z}) \approx \begin{pmatrix} -0.4622 \\ 0.2311 \end{pmatrix} \odot \begin{pmatrix} 0.1966 \\ 0.1966 \end{pmatrix} = \begin{pmatrix} -0.4622 \cdot 0.1966 \\ 0.2311 \cdot 0.1966 \end{pmatrix} \approx \begin{pmatrix} -0.0909 \\ 0.0454 \end{pmatrix}.$$
$$\nabla_{\mathbf{b}_1} L = \nabla_{\mathbf{z}} L \approx \begin{pmatrix} -0.0909 \\ 0.0454 \end{pmatrix}.$$
$$\nabla_{\mathbf{W}_1} L = (\nabla_{\mathbf{z}} L)\mathbf{x}^T \approx \begin{pmatrix} -0.0909 \\ 0.0454 \end{pmatrix} \begin{pmatrix} 1 & -1 \end{pmatrix} = \begin{pmatrix} -0.0909 \cdot 1 & -0.0909 \cdot (-1) \\ 0.0454 \cdot 1 & 0.0454 \cdot (-1) \end{pmatrix} = \begin{pmatrix} -0.0909 & 0.0909 \\ 0.0454 & -0.0454 \end{pmatrix}.$$
$$\nabla_{\mathbf{w}_2} L = (\hat{y} - y) \mathbf{a} \approx -0.2311 \begin{pmatrix} 0.2689 \\ 0.2689 \end{pmatrix} \approx \begin{pmatrix} -0.0621 \\ -0.0621 \end{pmatrix}.$$
$$\nabla_{b_2} L = \hat{y} - y \approx -0.2311.$$
