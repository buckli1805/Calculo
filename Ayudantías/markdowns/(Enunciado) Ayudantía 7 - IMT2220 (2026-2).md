# Ayudantía 7
Kevin Cardemil
kevin.cardemil@uc.cl

# I. Resumen de Contenido

## Método de descenso del gradiente
Para aproximar un mínimo de $f: \mathbb{R}^n \to \mathbb{R}$ partimos de un punto $x_0$ cualquiera y avanzamos en la dirección de mayor descenso, $-\nabla f$:
$$x_{k+1} = x_k - \alpha \nabla f(x_k),$$
donde $\alpha > 0$ es el **tamaño de paso**. Si $\alpha$ es muy pequeño el método converge lento. Si es muy grande, los iterados oscilan o divergen.

## Regla de la cadena matricial
| Función | Derivada |
| :------------------------------------ | :-------------------------------- |
| $F(x) = Ax - b$, con $A \in \mathbb{R}^{m \times n}$ | $J_F(x) = A$ |
| $g(u) = c^T u$ | $\nabla g(u) = c$ |
| $g(u) = u^T u = ||u||^2$ | $\nabla g(u) = 2u$ |
**Truco:** la Hessiana de $f$ es la jacobiana de su gradiente: $H_f(x) = J_{\nabla f(x)}$. (¿Por qué?)

## Criterio de la Hessiana
Si $x_0$ es un punto crítico, los valores propios de $H_f(x_0)$ deciden:
*   todos positivos implica mínimo local,
*   todos negativos implica máximo local,
*   y signos mixtos implica punto silla.
*   Si algún valor propio es 0, el criterio no concluye, y hay que estudiar $f$ directamente cerca de $x_0$.

# II. Ejercicios

## Problema 1
Considere la función
$$f(x,y) = x^2 + xy + y^2 - x - 2y.$$

(a) Encuentre el único punto crítico $x^*$ de $f$, calcule $H_f$ y sus valores propios, y muestre que $x^*$ es un mínimo global.
(b) Escriba la iteración de descenso de gradiente con paso constante $\alpha$ y muestre que el error $e_k = x_k - x^*$ cumple
$$e_{k+1} = (I - \alpha H_f)e_k.$$
(c) Partiendo de $(x_0, y_0) = (0, 0)$, calcule dos iteraciones con $\alpha = 0.5$ y con $\alpha = 0.8$. ¿Disminuye $f$ en ambos casos?
(d) Escriba $e_0 = av_1 + bv_2$, donde $v_1 = (1, 1)$ y $v_2 = (1, -1)$, y encuentre una fórmula cerrada para $e_k$. Use esa fórmula para:
    (i) determinar todos los $\alpha > 0$ para los que el método converge desde cualquier punto inicial;
    (ii) explicar lo que ocurrió con $\alpha = 0.8$ en (c).
(e) ¿Qué valor de $\alpha$ hace que el error se reduzca lo más rápido posible?

## Problema 2
Considere la función
$$f(x, y) = \sin x + \sin y + \sin(x + y), \quad (x, y) \in D = (0, 2\pi) \times (0, 2\pi).$$

Figura 1: Gráfico de f

(a) Encuentre todos los puntos críticos de $f$ en $D$. Indicación: si $x, y \in (0, 2\pi)$, entonces $\cos x = \cos y$ si y solo si $y = x$ o $y = 2\pi - x$. Además, use que $\cos 2x = 2 \cos^2 x - 1$.
(b) Calcule la matriz Hessiana de $f$ y clasifique cada punto crítico. *Pista:* Use que, si una matriz $A$ tiene $\lambda$ como valor propio, entonces $cA$ tiene $c\lambda$ como valor propio (para cualquier $c \in \mathbb{R}$).
(c) (Propuesto) En el punto donde el criterio de la Hessiana no concluye, estudie $f$ a lo largo de la recta $y = x$ para determinar su naturaleza de la siguiente manera:
    1. Evalúe $f$ en $(\pi + t, \pi + t)$ para $t \in \mathbb{R}$ pequeño y use que $\sin 2t = 2 \sin t \cos t$.
    2. ¿Cómo es el signo de $f$ cuando $0 < t < \pi$?
    3. ¿Cómo es el signo de $f$ cuando $-\pi < t < 0$?

(d) Usando que $f$ es $2\pi$-periódica en cada variable (es decir, cada $2\pi$ unidades se repite su gráfica), determine el máximo y el mínimo global de $f$ en todo $\mathbb{R}^2$.

## Problema 3
En mínimos cuadrados todas las observaciones pesan lo mismo. Muchas veces algunos datos son más confiables que otros (por ejemplo, porque se midieron con un mejor instrumento o se repitieron varias veces), y queremos darles más peso. Para esto se usa la **regresión ponderada**.
Sean $A \in \mathbb{R}^{m \times n}$, $b \in \mathbb{R}^m$ y $W = \text{diag}(w_1, ..., w_m)$ con $w_i > 0$. Definimos el error ponderado
$$E_W(x) = (Ax - b)^T W (Ax - b) = \sum_{i=1}^m w_i((Ax)_i - b_i)^2.$$

(a) Sean $F: \mathbb{R}^n \to \mathbb{R}^m$, $F(x) = Ax - b$, y $g: \mathbb{R}^m \to \mathbb{R}$, $g(u) = u^T W u$. Calcule $J_F(x)$ y $\nabla g(u)$ derivando coordenada a coordenada.
(b) Usando la regla de la cadena, demuestre que
$$\nabla E_W(x) = 2A^T W (Ax - b),$$
y deduzca que los puntos críticos de $E_W$ satisfacen las **ecuaciones normales ponderadas** $A^T W Ax = A^T W b$.
(c) Calcule la Hessiana de $E_W$ y muestre que $v^T H_{E_W} v \ge 0$ para todo $v \in \mathbb{R}^n$. Si además las columnas de $A$ son linealmente independientes, muestre que $H_{E_W}$ es definida positiva y concluya que el punto crítico es único y es el **mínimo global** de $E_W$.

## Problema 4 (Propuesto)
(a) (Formas cuadráticas) Para $a \in \mathbb{R}$, considere
$$Q_a = \begin{pmatrix} a & 1 & 0 \\ 1 & a & 1 \\ 0 & 1 & a \end{pmatrix}$$
Calcule los valores propios de $Q_a$ y determine para qué valores de $a$ la forma cuadrática $x \mapsto x^T Q_a x$ es definida positiva, definida negativa o indefinida. ¿Qué pasa en los valores de $a$ que quedan fuera de esos tres casos?
(b) (Hessiana singular) Considere
$$f(x, y) = (x^2 + y^2)e^{-(x^2+y^2)}.$$
    (i) Muestre que los puntos críticos de $f$ son el origen y todos los puntos de la circunferencia $x^2 + y^2 = 1$.
    (ii) Clasifique el origen con el criterio de la Hessiana.
    (iii) Muestre que $H_f(1,0)$ tiene un valor propio igual a 0, así que el criterio no concluye. Usando que $te^{-t} \le \frac{1}{e}$ para todo $t > 0$, muestre que todos los puntos de la circunferencia son **máximos globales**.
