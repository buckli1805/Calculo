# Ayudantía 6

Kevin Cardemil
kevin.cardemil@uc.cl

## I. Resumen de Contenido

### Puntos críticos

Sea $f: D \subset \mathbb{R}^n \to \mathbb{R}$ diferenciable. Un punto $x_0$ es un **punto crítico** de $f$ si
$$ \nabla f(x_0) = 0. $$
Por el Teorema de Fermat, todo extremo local en un punto interior de $D$ es un punto crítico. La recíproca es falsa: resolver $\nabla f = 0$ solo entrega **candidatos**, que pueden ser mínimos, máximos o puntos silla.

### Matriz Hessiana y Taylor de segundo orden

Si $f$ tiene segundas derivadas continuas, su **matriz Hessiana** es
$$ (H_f(x))_{ij} = \frac{\partial^2 f}{\partial x_i \partial x_j}(x), $$
que es simétrica (Teorema de Clairaut [¡que vimos en la ayudantía pasada!]). En un punto crítico $x_0$, la aproximación de Taylor de segundo orden da
$$ f(x_0 + h) = f(x_0) + \nabla f(x_0)^T h + \frac{1}{2} h^T H_f(x_0)h, $$
con $h$ de norma pequeña.
Si $x_0$ es un punto crítico,
$$ f(x_0 + h) - f(x_0) \approx \frac{1}{2} h^T H_f(x_0)h, \quad (\text{¿por qué?}) $$
así que el signo de $h^T H_f(x_0)h$ decide si hay un máximo, un mínimo, un punto silla o nada cerca de $x_0$.

### Valores propios

Los **valores propios** de una matriz $A \in \mathbb{R}^{n \times n}$ son los ceros $\lambda$ del **polinomio característico**
$$ p(\lambda) = \det(A - \lambda I) = 0. $$
Como $H_f$ es simétrica, todos sus valores propios son **números reales**.

> **Nota**
> ¡Si una matriz es diagonal, sus valores propios son justamente su diagonal!

### Criterio de la Hessiana

Sea $x_0$ un punto crítico y $\lambda_1, ..., \lambda_n$ los valores propios de $H_f(x_0)$.

| Valores propios de $H_f(x_0)$ | Conclusión          |
| :---------------------------- | :------------------ |
| Todos $> 0$                   | Mínimo local        |
| Todos $< 0$                   | Máximo local        |
| Hay alguno $> 0$ y alguno $< 0$ | Punto silla         |
| Alguno $= 0$ y los demás del mismo signo | El criterio **no concluye** |

## II. Ejercicios

### Problema 1

En clases quedó propuesto el siguiente ejercicio. Sea
$$ f(x,y) = x^4 + y^4 - 2x^2 - 4y^2. $$
(a) Encuentre todos los puntos críticos de $f$.
(b) Calcule la matriz Hessiana de $f$ y clasifique cada punto crítico.
(c) ¿Alguno de los extremos locales es global? Justifique.

#### Solución

(a) Calculamos el gradiente:
$$ \nabla f(x, y) = (4x^3 - 4x, 4y^3 - 8y) = (4x(x^2 - 1), 4y(y^2 - 2)). $$
Imponiendo $\nabla f = 0$, las dos ecuaciones están **desacopladas**:
$$ 4x(x^2 - 1) = 0 \Leftrightarrow x \in \{0, 1, -1\}, $$
$$ 4y(y^2 - 2) = 0 \Leftrightarrow y \in \{0, \sqrt{2}, -\sqrt{2}\}. $$
Combinando, obtenemos $3 \cdot 3 = 9$ puntos críticos:
$$ (0,0), \quad (0,\pm\sqrt{2}), \quad (\pm1,0), \quad (\pm1,\pm\sqrt{2}). $$

(b) Las segundas derivadas son
$$ f_{xx} = 12x^2 - 4, \quad f_{yy} = 12y^2 - 8, \quad f_{xy} = f_{yx} = 0, $$
así que
$$ H_f(x,y) = \begin{bmatrix} 12x^2 - 4 & 0 \\ 0 & 12y^2 - 8 \end{bmatrix}. $$
Como la Hessiana es **diagonal**, sus valores propios son directamente los elementos de la diagonal: $\lambda_1 = 12x^2 - 4$ y $\lambda_2 = 12y^2 - 8$. Notemos que
$x = 0 \Rightarrow \lambda_1 = -4$, $x = \pm1 \Rightarrow \lambda_1 = 8$, $y = 0 \Rightarrow \lambda_2 = -8$, $y = \pm\sqrt{2} \Rightarrow \lambda_2 = 16$.
Por lo tanto:

| Punto           | $(\lambda_1,\lambda_2)$ | Clasificación | $f$  |
| :-------------- | :---------------------- | :------------ | :--- |
| $(0,0)$         | $(-4, -8)$              | Máximo local  | $0$  |
| $(0,\pm\sqrt{2})$ | $(-4, 16)$              | Silla         | $-4$ |
| $(\pm1,0)$      | $(8,-8)$                | Silla         | $-1$ |
| $(\pm1,\pm\sqrt{2})$ | $(8,16)$                | Mínimo local  | $-5$ |

(c) Completando cuadrados,
$$ f(x,y) = (x^2 - 1)^2 + (y^2 - 2)^2 - 5 \ge -5, $$
con igualdad exactamente cuando $x^2 = 1$ e $y^2 = 2$. Luego los cuatro puntos $(\pm1, \pm\sqrt{2})$ son **mínimos globales**.
En cambio, $(0,0)$ **no** es máximo global: por ejemplo $f(x, 0) = x^4 - 2x^2 \to \infty$ cuando $x \to \infty$, así que $f$ no es acotada superiormente.

### Problema 2

Considere la función
$$ f(x, y) = x^3 + y^3 - 3xy. $$
(a) Encuentre los puntos críticos de $f$.
(b) Calcule los valores propios de la Hessiana en cada punto crítico y clasifíquelos.
(c) ¿Tiene $f$ un mínimo global en $\mathbb{R}^2$?

#### Solución

(a) El gradiente es
$$ \nabla f(x, y) = (3x^2 - 3y, 3y^2 - 3x). $$
Imponiendo $\nabla f = 0$:
$$ y = x^2, \quad x = y^2. $$
Reemplazando la primera en la segunda, $x = (x^2)^2 = x^4$, es decir, $x(x^3 - 1) = x(x - 1)(x^2 + x + 1) = 0$. Como $x^2 + x + 1 > 0$ para todo $x \in \mathbb{R}$ (su discriminante es negativo), las únicas soluciones reales son $x = 0$ y $x = 1$. Usando $y = x^2$, los puntos críticos son
$$ P_1 = (0,0), \quad P_2 = (1, 1). $$

(b) Las segundas derivadas son $f_{xx} = 6x, f_{yy} = 6y, f_{xy} = -3$, luego
$$ H_f(x, y) = \begin{bmatrix} 6x & -3 \\ -3 & 6y \end{bmatrix}. $$
En $P_1 = (0,0)$:
$$ H_f(0,0) = \begin{bmatrix} 0 & -3 \\ -3 & 0 \end{bmatrix}, \quad \det(H_f(0,0) - \lambda I) = \det \begin{bmatrix} -\lambda & -3 \\ -3 & -\lambda \end{bmatrix} = \lambda^2 - 9 = 0. $$
Los valores propios son $\lambda = \pm3$, de signos opuestos, así que $(0,0)$ es un **punto silla**.
En $P_2 = (1,1)$:
$$ H_f(1,1) = \begin{bmatrix} 6 & -3 \\ -3 & 6 \end{bmatrix}, \quad \det(H_f(1,1) - \lambda I) = (6 - \lambda)^2 - 9 = 0 \Leftrightarrow 6 - \lambda = \pm3. $$
Los valores propios son $\lambda = 3$ y $\lambda = 9$, ambos positivos, así que $(1,1)$ es un **mínimo local**, con $f(1, 1) = 1 + 1 - 3 = -1$.
Verificación con el atajo: $\text{tr} = 12 = 3 + 9$ y $\det = 36 - 9 = 27 = 3 \cdot 9$. $\checkmark$

(c) No. Sobre el eje $y = 0$ se tiene $f(x, 0) = x^3 \to -\infty$ cuando $x \to -\infty$, así que $f$ no está acotada inferiormente. El mínimo en $(1, 1)$ es solo **local**.

### Problema 3

Considere la función $f : \mathbb{R}^3 \to \mathbb{R}$ dada por
$$ f(x, y, z) = x^2 + y^2 + z^2 + xy + yz - 2x - 4y - 2z. $$
(a) Encuentre los puntos críticos de $f$.
(b) Calcule la matriz Hessiana $H_f$ y sus valores propios. Clasifique el punto crítico.
(c) Usando que $f$ es un polinomio de grado 2, argumente que el punto encontrado es en realidad un **mínimo global**, aprovechando que se cancelan derivadas en la aproximación de Taylor y calcule el valor mínimo.

#### Solución

(a) El gradiente es
$$ \nabla f(x, y, z) = (2x + y - 2, x + 2y + z - 4, y + 2z - 2). $$
Imponiendo $\nabla f = 0$ obtenemos el sistema lineal
$$ 2x + y = 2, $$
$$ x + 2y + z = 4, $$
$$ y + 2z = 2. $$
Restando la primera y la tercera ecuación: $(2x + y) - (y + 2z) = 2 - 2 \Rightarrow 2x - 2z = 0$, es decir, $x = z$. Reemplazando en la segunda, $x + 2y + x = 4 \Rightarrow 2x + 2y = 4$, o sea $x + y = 2$. Junto con $2x + y = 2$ se obtiene $x = 0$ e $y = 2$. El único punto crítico es
$$ P = (0,2,0). $$

(b) Las segundas derivadas son constantes:
$$ H_f = \begin{bmatrix} 2 & 1 & 0 \\ 1 & 2 & 1 \\ 0 & 1 & 2 \end{bmatrix}. $$
Calculamos el polinomio característico expandiendo por la primera fila:
$$ \det(H_f - \lambda I) = \det \begin{bmatrix} 2-\lambda & 1 & 0 \\ 1 & 2-\lambda & 1 \\ 0 & 1 & 2-\lambda \end{bmatrix} $$
$$ = (2-\lambda) \det \begin{bmatrix} 2-\lambda & 1 \\ 1 & 2-\lambda \end{bmatrix} - 1 \cdot \det \begin{bmatrix} 1 & 1 \\ 0 & 2-\lambda \end{bmatrix} + 0 $$
$$ = (2-\lambda)[(2-\lambda)^2 - 1] - (2-\lambda) $$
$$ = (2-\lambda)[(2-\lambda)^2 - 2]. $$
Igualando a cero: $2 - \lambda = 0$ o bien $(2 - \lambda)^2 = 2$. Los valores propios son
$$ \lambda_1 = 2, \quad \lambda_2 = 2 - \sqrt{2} \approx 0.586, \quad \lambda_3 = 2 + \sqrt{2} \approx 3.414. $$
Los tres son positivos, así que $P = (0,2, 0)$ es un **mínimo local**.

(c) Como $f$ es un polinomio de grado 2, todas sus derivadas de orden 3 o más son cero, por lo que la aproximación de Taylor de segundo orden es **exacta**. Como además $\nabla f(P) = 0$, para todo $h \in \mathbb{R}^3$:
$$ f(P + h) = f(P) + \frac{1}{2} h^T H_f h. $$
Como todos los valores propios de $H_f$ son positivos, $h^T H_f h > 0$ para todo $h \neq 0$. Luego $f(P+h) > f(P)$ para **todo** $h \neq 0$ (no solo para $h$ pequeño), y $P$ es el mínimo global. Su valor es
$$ f(0,2,0) = 0^2 + 2^2 + 0^2 + 0 \cdot 2 + 2 \cdot 0 - 2 \cdot 0 - 4 \cdot 2 - 2 \cdot 0 = 0 + 4 + 0 + 0 + 0 - 0 - 8 - 0 = -4. $$

### Problema 4 (Propuesto)

Sea $k \in \mathbb{R}$ un parámetro y considere
$$ f_k(x,y) = x^2 + kxy + y^2. $$
(a) Muestre que $(0,0)$ es un punto crítico de $f_k$ para todo $k$, y que es el **único** punto crítico si y solo si $k \neq \pm2$ (forme un sistema lineal y encuentre los valores de $k$ para los que es linealmente independiente, esto es, donde el determinante de la matriz es distinto de cero).
(b) Calcule los valores propios de $H_{f_k}$ en función de $k$ y clasifique $(0,0)$ según el valor de $k$.
(c) Estudie el caso $k = 2$. ¿Qué dice el criterio de la Hessiana? ¿Qué ocurre realmente?
(d) Considere $g(x,y) = x^2 + y^4$ y $h(x, y) = x^2 - y^4$. Muestre que ambas tienen un punto crítico en $(0,0)$ con la **misma** Hessiana, pero que en un caso es mínimo y en el otro es silla. ¿Por qué ocurre esto? ¿Qué le dice el criterio de la Hessiana?
