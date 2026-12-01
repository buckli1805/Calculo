# Ayudantía 7
Kevin Cardemil
kevin.cardemil@uc.cl

# I. Resumen de Contenido

## Método de descenso del gradiente

Para aproximar un mínimo de $f: \mathbb{R}^n \to \mathbb{R}$ partimos de un punto $x_0$ cualquiera y avanzamos en la dirección de mayor descenso, $-\nabla f$:

$x_{k+1} = x_k - \alpha\nabla f(x_k),$

donde $\alpha > 0$ es el **tamaño de paso**. Si $\alpha$ es muy pequeño el método converge lento. Si es muy grande, los iterados oscilan o divergen.

**Nota** Valores propios de $I - \alpha M$
Si $v$ es vector propio de una matriz $M$ con valor propio $\lambda$, es decir $Mv = \lambda v$, entonces

$(I - \alpha M)v = (1 - \alpha \lambda)v.$

## Regla de la cadena matricial

| Función | Derivada |
|---|---|
| $F(x) = Ax - b$, con $A \in \mathbb{R}^{m \times n}$ | $J_F(x) = A$ |
| $g(u) = c^T u$ | $\nabla g(u) = c$ |
| $g(u) = u^T u = ||u||^2$ | $\nabla g(u) = 2u$ |

**Truco:** la Hessiana de $f$ es la jacobiana de su gradiente: $H_f(x) = J_{\nabla f}(x)$. (¿Por qué?)

## Criterio de la Hessiana

Si $x_0$ es un punto crítico, los valores propios de $H_f(x_0)$ deciden:

*   todos positivos implica mínimo local,
*   todos negativos implica máximo local,
*   y signos mixtos implica punto silla.
*   Si algún valor propio es 0, el criterio **no concluye**, y hay que estudiar $f$ directamente cerca de $x_0$.

# II. Ejercicios

## Problema 1

Considere la función

$f(x,y) = x^2 + xy + y^2 - x - 2y.$

(a) Encuentre el único punto crítico $x^*$ de $f$, calcule $H_f$ y sus valores propios, y muestre que $x^*$ es un mínimo global.
(b) Escriba la iteración de descenso de gradiente con paso constante $\alpha$ y muestre que el error $e_k = x_k - x^*$ cumple

$e_{k+1} = (I - \alpha H_f)e_k.$

(c) Partiendo de $(x_0, y_0) = (0, 0)$, calcule dos iteraciones con $\alpha = 0.5$ y con $\alpha = 0.8$. ¿Disminuye $f$ en ambos casos?
(d) Escriba $e_0 = av_1 + bv_2$, donde $v_1 = (1, 1)$ y $v_2 = (1, -1)$, y encuentre una fórmula cerrada para $e_k$. Use esa fórmula para:
    (i) determinar todos los $\alpha > 0$ para los que el método converge desde cualquier punto inicial;
    (ii) explicar lo que ocurrió con $\alpha = 0.8$ en (c).

### Solución

(a) El gradiente es

$\nabla f(x,y) = (2x + y - 1, x + 2y - 2).$

Imponiendo $\nabla f = 0$: $2x + y = 1$ y $x + 2y = 2$. Multiplicando la segunda por 2 y restando, $3y = 3$, luego $y = 1$ y $x = 0$. El punto crítico es

$x^* = (0, 1),$
$f(x^*) = 0 + 0 + 1 - 0 - 2 = -1.$

La Hessiana es constante:

$H_f = \begin{bmatrix} 2 & 1 \\ 1 & 2 \end{bmatrix},$ $\det(H_f - \lambda I) = (2-\lambda)^2 - 1 = 0 \Leftrightarrow \lambda = 1 \text{ o } \lambda = 3.$

Ambos valores propios son positivos, así que $x^*$ es un mínimo local. Como $f$ es un polinomio de grado 2, su Taylor de segundo orden es exacto (ver la ayudantía anterior), y para todo $h \neq 0$

$f(x^* + h) = f(x^*) + \frac{1}{2}h^T H_f h > f(x^*).$

Luego $x^*$ es el mínimo global.

(b) La iteración es

$x_{k+1} = x_k - \alpha(2x_k + y_k - 1),$
$y_{k+1} = y_k - \alpha(x_k + 2y_k - 2).$

Notemos que $\nabla f(x) = H_f x - (1,2)$ y que $\nabla f(x^*) = 0$. Restando,

$\nabla f(x_k) = \nabla f(x_k) - \nabla f(x^*) = H_f(x_k - x^*) = H_f e_k.$

Así, $e_{k+1} = x_{k+1} - x^* = x_k - x^* - \alpha H_f e_k = (I - \alpha H_f)e_k.$

(c) Con $\alpha = 0.5$:

| k | $(x_k, y_k)$ | $f(x_k, y_k)$ | $(x_{k+1}, y_{k+1})$ | $f(x_{k+1}, y_{k+1})$ |
|---|---|---|---|---|
| 0 | (0,0) | (-1,-2) | (0.5, 1) | -0.75 |
| 1 | (0.5, 1) | (1,0.5) | (0,0.75) | -0.9375 |

Como $f(0, 0) = 0$, la función disminuye: $0 > -0.75 > -0.9375$, acercándose a $f(x^*) = -1$.
Con $\alpha = 0.8$:

| k | $(x_k, y_k)$ | $f(x_k, y_k)$ | $(x_{k+1}, y_{k+1})$ | $f(x_{k+1}, y_{k+1})$ |
|---|---|---|---|---|
| 0 | (0,0) | (-1,-2) | (0.8, 1.6) | 0.48 |
| 1 | (0.8, 1.6) | (2.2, 2) | (-0.96,0) | 1.8816 |

¡Ahora $f$ aumenta! Partimos en $f = 0$ y después de dos pasos estamos en $f \approx 1.88$.

(d) Tenemos $H_f v_1 = (3,3) = 3v_1$ y $H_f v_2 = (1, -1) = v_2$, así que $v_1, v_2$ son vectores propios con valores propios 3 y 1. Por la nota del resumen,

$(I - \alpha H_f)v_1 = (1 - 3\alpha)v_1,$
$(I - \alpha H_f)v_2 = (1 - \alpha)v_2.$

Como $e_0 = (0,0) - (0, 1) = (0, -1)$, resolvemos $a + b = 0$ y $a - b = -1$: $a = -\frac{1}{2}, b = \frac{1}{2}$. Aplicando $k$ veces la relación de (b),

$e_k = -\frac{1}{2}(1-3\alpha)^k \begin{bmatrix} 1 \\ 1 \end{bmatrix} + \frac{1}{2}(1-\alpha)^k \begin{bmatrix} 1 \\ -1 \end{bmatrix}.$

(i) Para un $e_0 = av_1 + bv_2$ cualquiera, la misma cuenta da $e_k = a(1 - 3\alpha)^k v_1 + b(1 - \alpha)^k v_2$. Esto tiende a 0 para todo $a, b$ si y solo si

$|1-3\alpha| < 1 \text{ y } |1-\alpha| < 1 \Leftrightarrow 0 < \alpha < \frac{2}{3}$

Esto es justamente $\alpha < \frac{2}{\lambda_{\max}}$ con $\lambda_{\max} = 3$.

(ii) Con $\alpha = 0.8 > \frac{2}{3}$ los factores son $1 - 3(0.8) = -1.4$ y $1 - 0.8 = 0.2$. La componente en $v_2$ converge, pero la componente en $v_1 = (1, 1)$ se multiplica por $-1.4$ en cada paso: cambia de signo y crece en tamaño. Los iterados oscilan cada vez más lejos de $x^*$ a lo largo de la recta $x^* + t(1, 1)$, que es la dirección de mayor curvatura.

## Problema 2

Considere la función

$f(x, y) = \sin x + \sin y + \sin(x + y), \quad (x, y) \in D = (0, 2\pi) \times (0, 2\pi).$

![Gráfico de f](image_placeholder.png)
Figura 1: Gráfico de f.

(a) Encuentre todos los puntos críticos de $f$ en $D$. **Indicación:** si $x, y \in (0, 2\pi)$, entonces $\cos x = \cos y$ si y solo si $y = x$ o $y = 2\pi - x$. Además, use que $\cos 2x = 2 \cos^2 x - 1$.
(b) Calcule la matriz Hessiana de $f$ y clasifique cada punto crítico. **Pista:** Use que, si una matriz $A$ tiene $\lambda$ como valor propio, entonces $cA$ tiene $c\lambda$ como valor propio (para cualquier $c \in \mathbb{R}$).
(c) (Propuesto) En el punto donde el criterio de la Hessiana no concluye, estudie $f$ a lo largo de la recta $y = x$ para determinar su naturaleza de la siguiente manera:
    1. Evalúe $f$ en $(\pi + t, \pi + t)$ para $t \in \mathbb{R}$ pequeño y use que $\sin 2t = 2 \sin t \cos t$.
    2. ¿Cómo es el signo de $f$ cuando $0 < t < \pi$?
    3. ¿Cómo es el signo de $f$ cuando $-\pi < t < 0$?
    4. ¿Qué puede concluir de lo anterior?
(d) Usando que $f$ es $2\pi$-periódica en cada variable (es decir, cada $2\pi$ unidades se repite su gráfica), determine el valor máximo y valor el mínimo global de $f$ en todo $\mathbb{R}^2$. **Pista:** ¿Es acotada la función?

### Solución

(a) El gradiente es

$\nabla f(x, y) = (\cos x + \cos(x + y), \cos y + \cos(x + y)).$

Restando ambas ecuaciones de $\nabla f = 0$ obtenemos $\cos x = \cos y$. Por la indicación hay dos casos.
**Caso $y = x$:** la primera ecuación queda $\cos x + \cos 2x = 0$. Usando $\cos 2x = 2 \cos^2 x - 1$ y llamando $c = \cos x$:

$2c^2 + c - 1 = 0 \Leftrightarrow (2c - 1)(c + 1) = 0 \Leftrightarrow c = \frac{1}{2} \text{ o } c = -1.$

En $(0, 2\pi)$ esto da $x = \frac{\pi}{3}, x = \frac{5\pi}{3}$ (de $c = \frac{1}{2}$) y $x = \pi$ (de $c = -1$).
**Caso $y = 2\pi - x$:** ahora $x + y = 2\pi$ y $\cos(x + y) = 1$, así que $\cos x = -1$, es decir, $x = \pi$ e $y = \pi$, que justamente conseguimos también en el caso anterior, jeje.
Los puntos críticos son

$P_1 = (\frac{\pi}{3}, \frac{\pi}{3}), \quad P_2 = (\pi, \pi), \quad P_3 = (\frac{5\pi}{3}, \frac{5\pi}{3})$

(b) Las segundas derivadas son

$f_{xx} = -\sin x - \sin(x + y),$
$f_{yy} = -\sin y - \sin(x + y),$
$f_{xy} = f_{yx} = -\sin(x + y).$

En $P_1$: $\sin(\frac{\pi}{3}) = \sin(\frac{2\pi}{3}) = \frac{\sqrt{3}}{2}$, luego

$H_f(P_1) = \begin{bmatrix} -\sqrt{3} & -\frac{\sqrt{3}}{2} \\ -\frac{\sqrt{3}}{2} & -\sqrt{3} \end{bmatrix} = -\frac{\sqrt{3}}{2} \begin{bmatrix} 2 & 1 \\ 1 & 2 \end{bmatrix}$

Los valores propios de $\begin{bmatrix} 2 & 1 \\ 1 & 2 \end{bmatrix}$ salen de $(2 - \lambda)^2 - 1 = 0$, es decir, $\lambda = 1$ y $\lambda = 3$. Por lo tanto, los de $H_f(P_1)$ son $-\frac{\sqrt{3}}{2}$ y $-\frac{3\sqrt{3}}{2}$, ambos negativos. $P_1$ es un **máximo local**, con $f(P_1) = \frac{3\sqrt{3}}{2}$.
En $P_3$: $\sin(\frac{5\pi}{3}) = -\frac{\sqrt{3}}{2}$ y $\sin(\frac{10\pi}{3}) = \sin(\frac{4\pi}{3}) = -\frac{\sqrt{3}}{2}$, luego

$H_f(P_3) = \frac{\sqrt{3}}{2} \begin{bmatrix} 2 & 1 \\ 1 & 2 \end{bmatrix}$

con valores propios $\frac{\sqrt{3}}{2}$ y $\frac{3\sqrt{3}}{2}$, ambos positivos. $P_3$ es un **mínimo local**, con $f(P_3) = -\frac{3\sqrt{3}}{2}$.
En $P_2$: $\sin \pi = \sin 2\pi = 0$, luego

$H_f(P_2) = \begin{bmatrix} 0 & 0 \\ 0 & 0 \end{bmatrix}$

Ambos valores propios son 0: el criterio **no concluye**.

(c) Notemos que $f(P_2) = 0$. Evaluamos en $(\pi + t, \pi + t)$, usando $\sin(\pi + t) = -\sin t$ y $\sin(2\pi + 2t) = \sin 2t$:

$f(\pi + t, \pi + t) = -2 \sin t + \sin 2t = -2 \sin t + 2 \sin t \cos t = -2 \sin t (1 - \cos t).$

Para $t$ pequeño y distinto de cero, $1 - \cos t > 0$. Entonces:
*   si $0 < t < \pi$, $\sin t > 0$ y $f(\pi + t, \pi + t) < 0 = f(P_2)$;
*   si $-\pi < t < 0$, $\sin t < 0$ y $f(\pi + t, \pi + t) > 0 = f(P_2)$.

Arbitrariamente cerca de $P_2$ hay puntos donde $f$ es mayor y puntos donde es menor que $f(P_2)$. Luego $P_2$ **no es extremo local: es un punto silla**.

(d) Como $f$ es $2\pi$-periódica en $x$ y en $y$, toma en $\mathbb{R}^2$ los mismos valores que en el cuadrado cerrado $[0, 2\pi] \times [0, 2\pi]$. Al ser continua en un conjunto cerrado y acotado, alcanza su máximo y su mínimo en algún punto. Como $\mathbb{R}^2$ no tiene borde, esos puntos son críticos.
Basta revisar los puntos críticos en $[0, 2\pi) \times [0, 2\pi)$, es decir, agregar los bordes $x = 0$ o $y = 0$ a lo hecho en (a). Si $x = 0$, la condición $\cos x = \cos y$ obliga a $y = 0$, pero $f(0, 0) = 1 + 1 = 2 \neq 0$. Por simetría, tampoco hay puntos críticos con $y = 0$. Luego los únicos son $P_1, P_2, P_3$, y comparando valores:

$\max_{\mathbb{R}^2} f = f(P_1) = \frac{3\sqrt{3}}{2}$
$\min_{\mathbb{R}^2} f = f(P_3) = -\frac{3\sqrt{3}}{2}$

## Problema 3

En mínimos cuadrados todas las observaciones pesan lo mismo. Muchas veces algunos datos son más confiables que otros (por ejemplo, porque se midieron con un mejor instrumento o se repitieron varias veces), y queremos darles más peso. Para esto se usa la **regresión ponderada**.
Sean $A \in \mathbb{R}^{m \times n}$, $b \in \mathbb{R}^m$ y $W = \text{diag}(w_1, ..., w_m)$ con $w_i > 0$. Definimos el error ponderado

$E_W(x) = (Ax - b)^T W (Ax - b) = \sum_{i=1}^m w_i ((Ax)_i - b_i)^2.$

(a) Sean $F : \mathbb{R}^n \to \mathbb{R}^m$, $F(x) = Ax - b$, y $g : \mathbb{R}^m \to \mathbb{R}$, $g(u) = u^T W u$. Calcule $J_F(x)$ y $\nabla g(u)$ derivando coordenada a coordenada.
(b) Usando la regla de la cadena, demuestre que

$\nabla E_W(x) = 2A^T W(Ax - b),$

y deduzca que los puntos críticos de $E_W$ satisfacen las **ecuaciones normales ponderadas** $A^T W Ax = A^T W b$.
(c) Calcule la Hessiana de $E_W$ y muestre que $v^T H_{E_W} v \ge 0$ para todo $v \in \mathbb{R}^n$. Si además las columnas de $A$ son linealmente independientes, muestre que $H_{E_W}$ es definida positiva y concluya que el punto crítico es único y es el mínimo global de $E_W$.

### Solución

(a) La $i$-ésima componente de $F$ es $F_i(x) = \sum_{j=1}^n A_{ij} x_j - b_i$, así que $\frac{\partial F_i}{\partial x_j} = A_{ij}$. Es decir,

$J_F(x) = A.$

Por otro lado, como $W$ es diagonal, $g(u) = \sum_{i=1}^m w_i u_i^2$, luego $\frac{\partial g}{\partial u_i} = 2w_i u_i$ y

$\nabla g(u) = \begin{bmatrix} 2w_1 u_1 \\ \vdots \\ 2w_m u_m \end{bmatrix} = 2Wu, \text{ o sea } J_g(u) = 2u^T W.$

(Aquí usamos que $W^T = W$.)

(b) Como $E_W = g \circ F$, la regla de la cadena da

$J_{E_W}(x) = J_g(F(x)) J_F(x) = 2(Ax - b)^T W A.$

Las dimensiones concuerdan: $(1 \times m)(m \times m)(m \times n) = 1 \times n$. Transponiendo, y usando $(MNP)^T = P^T N^T M^T$ y $W^T = W$,

$\nabla E_W(x) = J_{E_W}(x)^T = 2A^T W (Ax - b).$

Imponiendo $\nabla E_W(x) = 0$ obtenemos $A^T W Ax - A^T W b = 0$, es decir,

$A^T W Ax = A^T W b.$

Con $W = I$ recuperamos las ecuaciones normales usuales $A^T Ax = A^T b$.

(c) Escribimos el gradiente como $\nabla E_W(x) = 2A^T W Ax - 2A^T W b$, que es una función afín de la forma $Mx + c$. Por (a), su jacobiana es $M$, así que

$H_{E_W} = J_{\nabla E_W} = 2A^T W A,$

que es constante y simétrica. Para $v \in \mathbb{R}^n$, llamando $u = Av$,

$v^T H_{E_W} v = 2(Av)^T W (Av) = 2u^T W u = 2\sum_{i=1}^m w_i u_i^2 \ge 0.$

Si las columnas de $A$ son linealmente independientes y $v \neq 0$, entonces $u = Av \neq 0$. Como todos los $w_i > 0$, la suma es estrictamente positiva. Así, $H_{E_W}$ es **definida positiva**.

En particular, 0 no es valor propio de $A^T W A$, que es invertible, y el punto crítico $x^* = (A^T W A)^{-1} A^T W b$ es único. Como $E_W$ es un polinomio de grado 2, su Taylor de segundo orden es exacto, y para todo $h \neq 0$

$E_W(x^* + h) = E_W(x^*) + \frac{1}{2}h^T H_{E_W} h > E_W(x^*).$

Luego $x^*$ es el **mínimo global** de $E_W$.

## Problema 4 (Propuesto)

(a) (Formas cuadráticas) Para $a \in \mathbb{R}$, considere

$Q_a = \begin{bmatrix} a & 1 & 0 \\ 1 & a & 1 \\ 0 & 1 & a \end{bmatrix}$

Calcule los valores propios de $Q_a$ y determine para qué valores de $a$ la forma cuadrática $x \mapsto x^T Q_a x$ es definida positiva, definida negativa o indefinida. ¿Qué pasa en los valores de $a$ que quedan fuera de esos tres casos?

(b) (Hessiana singular) Considere

$f(x,y) = (x^2 + y^2)e^{-(x^2+y^2)}.$

(i) Muestre que los puntos críticos de $f$ son el origen y todos los puntos de la circunferencia $x^2 + y^2 = 1$.
(ii) Clasifique el origen con el criterio de la Hessiana.
(iii) Muestre que $H_f(1,0)$ tiene un valor propio igual a 0, así que el criterio no concluye. Usando que $te^{-t} \le \frac{1}{e}$ para todo $t \ge 0$, muestre que todos los puntos de la circunferencia son **máximos globales**.
