Cálculo para Ciencia de Datos
(IMT2220)

Ayudantía 6

Kevin Cardemil
kevin.cardemil@uc.cl

# I. Resumen de Contenido

## Puntos críticos

Sea $f: D \subset \mathbb{R}^n \to \mathbb{R}$ diferenciable. Un punto $x_0$ es un **punto crítico** de $f$ si
$$ \nabla f(x_0) = 0. $$
Por el Teorema de Fermat, todo extremo local en un punto interior de $D$ es un punto crítico. La recíproca es falsa: resolver $\nabla f = 0$ solo entrega **candidatos**, que pueden ser mínimos, máximos o puntos silla.

## Matriz Hessiana y Taylor de segundo orden

Si $f$ tiene segundas derivadas continuas, su **matriz Hessiana** es
$$ (H_f(x))_{ij} = \frac{\partial^2 f}{\partial x_i \partial x_j}(x), $$
que es simétrica (Teorema de Clairaut [¡que vimos en la ayudantía pasada!]). En un punto crítico $x_0$, la aproximación de Taylor de segundo orden da
$$ f(x_0 + h) = f(x_0) + \nabla f(x_0)^T h + \frac{1}{2} h^T H_f(x_0)h, $$
con $h$ de norma pequeña.
Si $x_0$ es un punto crítico,
$$ f(x_0 + h) - f(x_0) = \frac{1}{2} h^T H_f(x_0)h, \quad (\text{¿por qué?}) $$
así que el signo de $h^T H_f(x_0)h$ decide si hay un máximo, un mínimo, un punto silla o nada cerca de $x_0$.

## Valores propios

Los **valores propios** de una matriz $A \in \mathbb{R}^{n \times n}$ son los ceros $\lambda$ del **polinomio característico**
$$ p(\lambda) = \det(A - \lambda I) = 0. $$
Como $H_f$ es simétrica, todos sus valores propios son **números reales**.

**Nota**
¡Si una matriz es diagonal, sus valores propios son justamente su diagonal!

## Criterio de la Hessiana

Sea $x_0$ un punto crítico y $\lambda_1, ..., \lambda_n$ los valores propios de $H_f(x_0)$.

| Valores propios de $H_f(x_0)$             | Conclusión            |
| :---------------------------------------- | :-------------------- |
| Todos $> 0$                               | Mínimo local          |
| Todos $< 0$                               | Máximo local          |
| Hay alguno $> 0$ y alguno $< 0$           | Punto silla           |
| Alguno $= 0$ y los demás del mismo signo | El criterio no concluye |

# II. Ejercicios

## Problema 1

En clases quedó propuesto el siguiente ejercicio. Sea
$$ f(x,y) = x^4 + y^4 - 2x^2 - 4y^2. $$
(a) Encuentre todos los puntos críticos de $f$.
(b) Calcule la matriz Hessiana de $f$ y clasifique cada punto crítico.
(c) ¿Alguno de los extremos locales es global? Justifique.

## Problema 2

Considere la función
$$ f(x, y) = x^3 + y^3 - 3xy. $$
(a) Encuentre los puntos críticos de $f$.
(b) Calcule los valores propios de la Hessiana en cada punto crítico y clasifíquelos.
(c) ¿Tiene $f$ un mínimo global en $\mathbb{R}^2$?

## Problema 3

Considere la función $f : \mathbb{R}^3 \to \mathbb{R}$ dada por
$$ f(x, y, z) = x^2 + y^2 + z^2 + xy + yz - 2x - 4y - 2z. $$
(a) Encuentre los puntos críticos de $f$.
(b) Calcule la matriz Hessiana $H_f$ y sus valores propios. Clasifique el punto crítico.
(c) Usando que $f$ es un polinomio de grado 2, argumente que el punto encontrado es en realidad un **mínimo global**, aprovechando que se cancelan derivadas en la aproximación de Taylor y calcule el valor mínimo.

## Problema 4 (Propuesto)

Sea $k \in \mathbb{R}$ un parámetro y considere
$$ f_k(x,y) = x^2 + kxy + y^2. $$
(a) Muestre que $(0,0)$ es un punto crítico de $f_k$ para todo $k$, y que es el **único** punto crítico si y solo si $k \neq \pm 2$ (forme un sistema lineal y encuentre los valores de $k$ para los que es linealmente independiente, esto es, donde el determinante de la matriz es distinto de cero).
(b) Calcule los valores propios de $H_{f_k}$ en función de $k$ y clasifique $(0,0)$ según el valor de $k$.
(c) Estudie el caso $k = 2$. ¿Qué dice el criterio de la Hessiana? ¿Qué ocurre realmente?
(d) Considere $g(x,y) = x^2 + y^4$ y $h(x, y) = x^2 - y^4$. Muestre que ambas tienen un punto crítico en $(0,0)$ con la **misma Hessiana**, pero que en un caso es mínimo y en el otro es silla. ¿Por qué ocurre esto? ¿Qué le dice el criterio de la Hessiana?
