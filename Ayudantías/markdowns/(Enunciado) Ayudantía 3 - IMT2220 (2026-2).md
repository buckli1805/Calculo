# Ayudantía 3

## I. Resumen de Contenido
Sea $f: \mathbb{R}^2 \to \mathbb{R}$ una función escalar. Definimos sus **derivadas parciales** (con respecto a $x$ y a $y$) en el punto $(x_0, y_0) \in \mathbb{R}^2$ como
$$f_x(x_0, y_0) = \frac{\partial f}{\partial x}(x_0, y_0) = \lim_{h \to 0} \frac{f(x_0 + h, y_0) - f(x_0, y_0)}{h}$$
$$f_y(x_0, y_0) = \frac{\partial f}{\partial y}(x_0, y_0) = \lim_{h \to 0} \frac{f(x_0, y_0 + h) - f(x_0, y_0)}{h}$$
Por medio de la ecuación paramétrica del plano, podemos encontrar el **plano tangente** al gráfico de $f$ en el punto $(x_0, y_0)$,
$$z = f_x(x_0, y_0)(x - x_0) + f_y(x_0, y_0)(y - y_0) + f(x_0, y_0).$$
Podemos pensar al plano tangente en $(x_0, y_0)$ como una función de $x, y$ haciendo $L(x, y) = z$. Así, se obtiene la **aproximación lineal afín** de $f$ en $(x_0, y_0)$,
$$L(x, y) = f_x(x_0, y_0)(x - x_0) + f_y(x_0, y_0)(y - y_0) + f(x_0, y_0).$$

## II. Ejercicios

### Problema 1
Calcule las primeras derivadas parciales de la función.
(a) $f(x, y) = y^5 - 3xy$.
(b) $f(x, y) = x/y$.
(c) $f(x, y) = x/(x + y)^2$.
(d) $f(x, y) = e^y/(x + y^2)$.
(e) $f(x, y) = x^y$.
Pista: Recuerde que, si $f(x) = a^x$, para $a \in \mathbb{R}$ y $x \in \mathbb{R}$, entonces
$$\frac{df(x)}{dx} = a^x \ln a.$$

### Problema 2
Sea $f: \mathbb{R}^2 \to \mathbb{R}$ definida por
$$f(x, y) = \begin{cases} \frac{x^2y}{x^2+y^2} & \text{si } (x, y) \neq (0,0) \\ 0 & \text{en otro caso.} \end{cases}$$
(a) Calcule $f_x(0,0)$ y $f_y(0, 0)$ usando la definición de derivada parcial.
(b) Calcule $f_x(x, y)$ y $f_y(x, y)$ para $(x, y) \neq (0, 0)$ usando esta vez las reglas usuales de derivación (como la regla del cociente).

### Problema 3
Sea $f(x, y) = xe^{xy} + y^2$.
(a) Encuentre la ecuación del plano tangente al gráfico de $f$ en el punto $(x_0, y_0) = (1, 0)$.
(b) Use el plano tangente de la parte (a) para aproximar $f(1.02, -0.05)$, y compárelo con el valor exacto, $f(1.02, -0.05) = 0.96979$ (obtenido con una calculadora), calculando el error absoluto de la aproximación.

### Problema 4
Sea $h(x, y) = 1 - xy \cos(\pi y)$.
(a) Encuentre la aproximación lineal afín de $h$ en el punto $(1,1)$ y úsela para aproximar $h(1.03, 0.98)$.
(b) Dé un ejemplo de una función $m(x, y)$ tal que su aproximación lineal afín en cualquier punto $(x, y) \in \mathbb{R}^2$ coincida exactamente con $m(x, y)$ (es decir, $L(x, y) = m(x, y)$).

### Problema Propuesto
Sea $f: \mathbb{R}^2 \to \mathbb{R}$ la función definida por
$$f(x, y) = x^2e^{xy} - y\ln(x^2 + 1) + \frac{x}{y + 1}$$
(a) Calcule $\frac{\partial f}{\partial x}(x, y)$ y $\frac{\partial f}{\partial y}(x, y)$ para todo punto donde $f$ esté bien definida, y evalúelas en el punto $P_0 = (1, 1)$.
(b) Usando los resultados de (a), determine la ecuación del plano tangente al gráfico de $f$ en $P_0 = (1, 1)$. Exprésela primero en la forma
$$z = f(x_0, y_0) + f_x(x_0, y_0)(x - x_0) + f_y(x_0, y_0)(y - y_0),$$
y luego en la forma general $Ax + By + Cz + D = 0$ (deje las constantes en términos exactos de $e$ y $\ln 2$, sin aproximar numéricamente).
(c) Use el plano tangente de (b) para estimar el valor de $f(0.9,1.1)$. Calcule luego el valor exacto de $f(0.9, 1.1)$ con calculadora y determine el error absoluto de la aproximación.
(d) Sea $p: \mathbb{R}^2 \to \mathbb{R}$ la función
$$p(x, y) = \begin{cases} \frac{x^2+y^2}{x+y} & \text{si } (x, y) \neq (0,0) \\ 0 & \text{si } (x, y) = (0,0). \end{cases}$$
Calcule $p_x(0,0)$ y $p_y(0, 0)$ usando **exclusivamente** la definición de derivada parcial como límite (no puede usar las reglas usuales de derivación, ya que estas no aplican directamente en el punto de quiebre de la función).
(e) Considere ahora la familia de funciones, indexada por $k \in \mathbb{R}$,
$$G_k(x, y) = x^2e^{xy} + kxy^2.$$
Determine si existe algún valor de $k$ tal que el plano tangente al gráfico de $G_k$ en el punto $(1,1)$ sea **paralelo** al plano tangente de $f$ en $P_0 = (1, 1)$ encontrado en la parte (b). Si existe, encuéntrelo. Si no existe, demuestre por qué ningún $k$ funciona.
