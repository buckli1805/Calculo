Ayudantía 2

## I. Resumen de Contenido

Sea $f: \mathbb{R}^2 \to \mathbb{R}$ una función escalar. Definimos sus **derivadas parciales** (con respecto a x y a y) en el punto $(x_0, y_0) \in \mathbb{R}^2$ como

$$f_x(x_0, y_0) = \frac{\partial f}{\partial x} f(x_0, y_0) = \lim_{h\to 0} \frac{f(x_0 + h, y_0) - f(x_0, y_0)}{h}$$

$$f_y(x_0, y_0) = \frac{\partial f}{\partial y} f(x_0, y_0) = \lim_{h\to 0} \frac{f(x_0, y_0 + h) - f(x_0, y_0)}{h}$$

Por medio de la ecuación paramétrica del plano, podemos encontrar el **plano tangente** al gráfico de $f$ en el punto $(x_0, y_0)$,

$$z = f_x(x_0, y_0)(x - x_0) + f_y(x_0, y_0)(y - y_0) + f(x_0, y_0).$$

Podemos pensar al plano tangente en $(x_0, y_0)$ como una función de $x$, $y$ haciendo $L(x, y) = z$. Así, se obtiene la **aproximación lineal afín** de $f$ en $(x_0, y_0)$,

$$L(x, y) = f_x(x_0, y_0)(x - x_0) + f_y(x_0, y_0)(y - y_0) + f(x_0, y_0).$$

## II. Ejercicios

### Problema 1
Calcule las primeras derivadas parciales de la función.
(a) $f(x, y) = y^5 – 3xy$.
(b) $f(x,y) = x/y$.
(c) $f(x,y) = x/(x + y)^2$.
(d) $f(x,y) = e^y/(x + y^2)$.
(e) $f(x,y) = x^y$.

Pista: Recuerde que, si $f(x) = a^x$, para $a \in \mathbb{R}$ y $x \in \mathbb{R}$, entonces

$$\frac{df(x)}{dx} = a^x \ln a.$$

Solución
(a) Derivando respecto a x (con y constante) y luego respecto a y (con x constante):
$f_x(x, y) = -3y$, $f_y(x, y) = 5y^4 – 3x$

(b) Basta usar la regla de la potencia (en caso de que no recuerdes la regla del cociente, si no puedes usarla también), escribiendo $f(x, y) = xy^{-1}$:
$f_x(x,y) = \frac{1}{y}$, $f_y(x,y) = -\frac{x}{y^2}$

(c) Escribimos $f(x,y) = x(x + y)^{-2}$ y usamos la regla del producto.
Para $f_x$:
$$f_x(x, y) = (x + y)^{-2} + x \cdot (-2)(x + y)^{-3} = \frac{(x + y) - 2x}{(x + y)^3} = \frac{y-x}{(x + y)^3}$$
Para $f_y$, como x es constante respecto a y, solo derivamos el factor $(x + y)^{-2}$:
$$f_y(x, y) = -2\frac{x}{(x + y)^3}$$

(d) Para $f_x$, $e^y$ es constante respecto a x:
$$f_x(x, y) = \frac{e^y}{(x + y^2)^2}$$
Para $f_y$ usamos la regla del cociente:
$$f_y(x, y) = \frac{e^y (x + y^2) – e^y (2y)}{(x + y^2)^2} = \frac{e^y (x + y^2 – 2y)}{(x + y^2)^2}$$

(e) Para $f_x$, y es un exponente constante (regla de la potencia usual):
$f_x(x,y) = yx^{y-1}$
Para $f_y$, ahora x es una «base constante» elevada a y, así que usamos la pista dada:
$f_y(x, y) = x^y \ln x$

### Problema 2
Sea $f: \mathbb{R}^2 \to \mathbb{R}$ definida por
$$f(x, y) = \begin{cases} \frac{x^2y}{x^2+y^2} & \text{si } (x, y) \neq (0,0) \\ 0 & \text{en otro caso.} \end{cases}$$
(a) Calcule $f_x (0,0)$ y $f_y (0, 0)$ usando la definición de derivada parcial.
(b) Calcule $f_x(x, y)$ y $f_y(x, y)$ para $(x, y) \neq (0, 0)$ usando esta vez las reglas usuales de derivación (como la regla del cociente).

Solución
(a) El origen es un punto «conflictivo» para la fórmula de $f$, así que no podemos simplemente derivar y reemplazar: hay que ir directo a la definición de límite.
$$f_x(0, 0) = \lim_{h\to 0} \frac{f(h, 0) - f(0,0)}{h}$$
Como $f(h, 0) = h^2 \cdot \frac{0}{h^2+0^2} = 0$ para todo $h \neq 0$:
$$f_x (0, 0) = \lim_{h\to 0} \frac{0-0}{h} = 0$$
Análogamente, $f(0, h) = 0^2 \cdot \frac{h}{0^2+h^2} = 0$, con lo cual
$$f_y (0, 0) = \lim_{h\to 0} \frac{f(0, h) - f(0,0)}{h} = \lim_{h\to 0} \frac{0}{h} = 0$$

(b) Lejos del origen la función es una fracción «normal» (porque no tendremos que preocuparnos del caso $(x, y) = (0,0)$), así que podemos aplicar la regla del cociente sin problema:
$$f_x(x,y) = \frac{2xy(x^2 + y^2) – x^2y(2x)}{(x^2 + y^2)^2} = \frac{2xy^3}{(x^2 + y^2)^2}$$
$$f_y(x, y) = \frac{x^2(x^2 + y^2) – x^2y(2y)}{(x^2 + y^2)^2} = \frac{x^2 (x^2 - y^2)}{(x^2 + y^2)^2}$$

### Problema 3
Sea $f(x, y) = x e^{xy} + y^2$.
(a) Encuentre la ecuación del plano tangente al gráfico de $f$ en el punto $(x_0, y_0) = (1,0)$.
(b) Use el plano tangente de la parte (a) para aproximar $f(1.02, -0.05)$, y compárelo con el valor exacto, $f (1.02, -0.05) = 0.96979$ (obtenido con una calculadora), calculando el error absoluto de la aproximación.

Solución
(a) Calculamos las derivadas parciales (regla del producto en el primer término):
$f_x(x, y) = e^{xy} + xy e^{xy} = e^{xy}(1 + xy)$, $f_y(x,y) = x^2 e^{xy} + 2y$
Evaluamos en $(1,0)$:
$f(1,0) = 1$, $f_x(1,0) = 1$, $f_y(1,0) = 1$
Con esto, el plano tangente queda
$z = f_x (1,0)(x - 1) + f_y(1, 0)(y – 0) + f(1, 0) = (x - 1) + y + 1 = x + y$

(b) Como el plano tangente es la mejor aproximación lineal cerca de $(1,0)$, evaluamos $L(x, y) = x + y$ ahí:
$L(1.02, -0.05) = 1.02 + (-0.05) = 0.97$

Comparando con el valor exacto $f(1.02, -0.05) = 0.96979$, el error absoluto es
$$|0.97 - 0.96979| = 0.00021$$
¡Un error súper pequeño! Tiene sentido, ya que $(1.02, -0.05)$ está muy cerca de $(1,0)$.

### Problema 4
Sea $h(x, y) = 1 - xy \cos(\pi y)$.
(a) Encuentre la aproximación lineal afín de $h$ en el punto $(1,1)$ y úsela para aproximar $h(1.03, 0.98)$.
(b) Dé un ejemplo de una función $m(x, y)$ tal que su aproximación lineal afín en cualquier punto $(x, y) \in \mathbb{R}^2$ coincida exactamente con $m(x, y)$ (es decir, $L(x, y) = m(x,y)$).

Solución
(a) Calculamos las derivadas parciales. Para $h_x$, el factor $y \cos(\pi y)$ es constante respecto a x:
$h_x(x, y) = -y \cos(\pi y)$
Para $h_y$ usamos la regla del producto sobre $xy \cos(\pi y)$:
$h_y(x, y) = -x \cos(\pi y) + xy\pi \sin(\pi y)$
Evaluamos en $(1, 1)$ (recordando que $\cos(\pi) = -1$ y $\sin(\pi) = 0$):
$h(1, 1) = 1 – 1 \cdot 1 \cdot (-1) = 2$, $h_x(1,1) = 1$, $h_y(1,1) = 1$
Luego, la aproximación lineal afín es
$L(x, y) = h(1,1) + h_x(1,1)(x - 1) + h_y(1, 1)(y - 1) = 2 + (x - 1) + (y - 1) = x + y$
Y la aproximación pedida:
$h(1.03, 0.98) \approx L(1.03, 0.98) = 1.03 + 0.98 = 2.01$

(b) Pensemos: la aproximación lineal afín $L$ de cualquier función es, por construcción, un plano (una función afín en $x, y$). Entonces, para que $L(x, y) = m(x, y)$ en todo punto, ¡basta con que $m$ ya sea afín! En ese caso, el «plano tangente» al gráfico de $m$ es el gráfico de $m$ mismo.
Por ejemplo:
$m(x, y) = x + y$
(o, en general, cualquier $m(x, y) = ax + by + c$ con $a, b, c \in \mathbb{R}$).

### Problema Propuesto
Sea $f: \mathbb{R}^2 \to \mathbb{R}$ la función definida por
$$f(x,y) = x^2 e^{xy} – y \ln(x^2 + 1) + \frac{x}{y+1}$$
(a) Calcule $\frac{\partial f}{\partial x}(x, y)$ y $\frac{\partial f}{\partial y}(x, y)$ para todo punto donde $f$ esté bien definida, y evalúelas en el punto $P_0 = (1, 1)$.
(b) Usando los resultados de (a), determine la ecuación del plano tangente al gráfico de $f$ en $P_0 = (1, 1)$. Exprésela primero en la forma
$z = f(x_0, y_0) + f_x(x_0, y_0)(x - x_0) + f_y(x_0, y_0)(y - y_0)$,
y luego en la forma general $Ax + By + Cz + D = 0$ (deje las constantes en términos exactos de $e$ y $\ln 2$, sin aproximar numéricamente).

(c) Use el plano tangente de (b) para estimar el valor de $f(0.9, 1.1)$. Calcule luego el valor exacto de $f(0.9, 1.1)$ con calculadora y determine el error absoluto de la aproximación.
(d) Sea $p: \mathbb{R}^2 \to \mathbb{R}$ la función
$$p(x, y) = \begin{cases} \frac{x+y}{x^2+y^2} & \text{si } (x, y) \neq (0,0) \\ 0 & \text{si } (x, y) = (0,0). \end{cases}$$
Calcule $p_x (0,0)$ y $p_y(0, 0)$ usando exclusivamente la definición de derivada parcial como límite (no puede usar las reglas usuales de derivación, ya que estas no aplican directamente en el punto de quiebre de la función).
(e) Considere ahora la familia de funciones, indexada por $k \in \mathbb{R}$,
$G_k(x, y) = x^2 e^{xy} + kxy^2$.
Determine si existe algún valor de $k$ tal que el plano tangente al gráfico de $G_k$ en el punto $(1,1)$ sea paralelo al plano tangente de $f$ en $P_0 = (1, 1)$ encontrado en la parte (b). Si existe, encuéntrelo. Si no existe, demuestre por qué ningún $k$ funciona.
