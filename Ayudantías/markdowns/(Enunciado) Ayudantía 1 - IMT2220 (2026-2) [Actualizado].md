# Ayudantía 1

## I. Resumen de Contenido

### Definición Métricas

Una función $d: \mathbb{R}^n \times \mathbb{R}^n \to \mathbb{R}$ es una **métrica** si satisface:
(1) (**Positividad**) Para cualesquiera $x, y \in \mathbb{R}^n$,
$$d(x, y) \ge 0.$$
(2) (**Separación**) Se tiene
$$d(x, y) = 0 \quad \text{si, y sólo si} \quad x = y.$$
(3) (**Simetría**) Para cualesquiera $x, y \in \mathbb{R}^n$,
$$d(x, y) = d(y, x).$$
(4) (**Desigualdad triangular**) Para cualesquiera $x, y, z \in \mathbb{R}^n$,
$$d(x, z) \le d(x, y) + d(y, z).$$

Recordemos algunas propiedades del valor absoluto $|\cdot| : \mathbb{R} \to \mathbb{R}$:
(a) Es no negativo: $|x| \ge 0$ para todo $x \in \mathbb{R}$.
(b) Separa: $|x| = 0$ si y sólo si $x = 0$.
(c) Es homogéneo: $|\lambda x| = |\lambda||x|$ para cualesquiera $\lambda, x \in \mathbb{R}$.
(d) Satisface la desigualdad triangular: $|x + y| \le |x| + |y|$.
Generalizaremos la noción de tamaño del valor absoluto a mayores dimensiones.

### Definición Normas

Una función $||\cdot|| : \mathbb{R}^n \to \mathbb{R}$ es una **norma** si satisface:
(1) (**No negatividad**) Para todo $x \in \mathbb{R}^n$, $||x|| \ge 0$.
(2) (**Separación**) Se tiene
$$||x|| = 0 \quad \text{si, y sólo si} \quad x = 0.$$
(3) (**Homogeneidad**) Para cualquier $\lambda \in \mathbb{R}$ y todo $x \in \mathbb{R}^n$,
$$||\lambda x|| = |\lambda|||x||.$$
(4) (**Desigualdad triangular**) Para cualesquiera $x, y \in \mathbb{R}^n$,
$$||x + y|| \le ||x|| + ||y||.$$

### Definición Bolas

Dada una norma $||\cdot|| : \mathbb{R}^n \to \mathbb{R}$ se define:
(a) La **bola abierta** centrada en $\hat{x}$ y de radio $R$,
$$B(\hat{x}, R) = \{x \in \mathbb{R}^n : ||x - \hat{x}|| < R\}.$$
(b) La **bola cerrada** centrada en $\hat{x}$ y de radio $R$,
$$\bar{B}(\hat{x}, R) = \{x \in \mathbb{R}^n : ||x - \hat{x}|| \le R\}.$$

### Definición Convergencia

Sea $(x_k)_k \subseteq \mathbb{R}^n$ y $x^* \in \mathbb{R}^n$. Diremos que $(x_k)$ **converge** a $x^*$ si existe una norma $||\cdot||$ tal que
$$\lim_{k \to \infty} ||x_k - x^*|| = 0.$$
En ese caso, escribimos $x_k \to x^*$.

### Teorema

Una sucesión $(x_k) \subseteq \mathbb{R}^n$ converge a $x^* \in \mathbb{R}^n$ si, y sólo si, toda entrada de $x_k$ converge a la entrada correspondiente de $x^*$.

### Definición Conjuntos abiertos y conjuntos cerrados

Sea $A \subseteq \mathbb{R}^n$. Diremos que $A$ es **cerrado** si toda sucesión en $A$ convergente, tiene su límite en $A$. Por otro lado, diremos que $A$ es **abierto** si su complemento, $A^c = \mathbb{R}^n \setminus A$, es cerrado.

*   Equivalentemente, $A \subseteq \mathbb{R}^n$ es abierto si, para todo $\hat{x} \in A$, existe $R > 0$ tal que $B(\hat{x}, R) \subseteq A$.

### Definición Acotado

Un conjunto $A \subseteq \mathbb{R}^n$ es **acotado** si existe $R > 0$ tal que $A \subseteq B(0, R)$.

### Definición Compacto

$A \subseteq \mathbb{R}^n$ es **compacto** si es cerrado y acotado.

### Definición Producto interno

El **producto interno** es una función $\langle\cdot, \cdot\rangle : \mathbb{R}^n \times \mathbb{R}^n \to \mathbb{R}$ tal que, para todo $x, y \in \mathbb{R}^n$,
$$\langle x, y \rangle = \sum_{i=1}^n x_i y_i \quad (= x^T y = x \cdot y).$$

Una fórmula muy utilizada es
$$||x||^2 = \langle x, x \rangle$$

### Definición

*   Dos vectores $x, y \in \mathbb{R}^n$ son **ortogonales** si $\langle x, y \rangle = 0$.
*   Se interpreta como que los vectores son «independientes» o «no correlacionados».

### Definición Similitud Coseno

Definimos
$$\text{CosSim}(x, y) = \frac{\langle x, y \rangle}{||x||_2 ||y||_2}.$$

## II. Ejercicios

### Problema 1

Dos clientes de un banco se representan como vectores (edad, ingreso, gasto, compras):
$A = (30, 1000, 200, 5)$, $B = (40, 1100, 210, 6)$.
(a) Calcule $d_1(A, B)$, $d_2(A, B)$ y $d_\infty(A, B)$.
(b) ¿Qué variable domina el valor de $d_2(A, B)$? Justifique observando las diferencias coordenada a coordenada.
(c) Sin calcular nada, explique brevemente si normalizar las variables antes de calcular la distancia podría cambiar su respuesta en (b).

### Problema 2

Sea $x = (x_1, x_2) \in \mathbb{R}^2$. Demuestre que la función $||\cdot|| : \mathbb{R}^2 \to \mathbb{R}$ dada por
$$||x|| = 2|x_1| + 3|x_2|$$
es una norma.
**Pista:** Verifique cada una de las condiciones que definen a una norma aprovechando las propiedades del valor absoluto.

### Problema 3

Considere la sucesión $x_k \in \mathbb{R}^2$ dada por
$$x_k = \left( \frac{2k+1}{k}, \frac{(-1)^k}{k} \right)$$
(a) Calcule $x_1, x_2, x_3$ y $x_5$.
(b) Analice el límite de cada coordenada por separado cuando $k \to \infty$.
(c) ¿Converge la sucesión $x_k$? Si es así, indique el valor límite $x^*$.

### Problema 4

Clasifique cada conjunto como abierto, cerrado, acotado y/o compacto. Primero, explique brevemente por qué cree que el conjunto es de cierto tipo. Luego, intente dar una demostración usando los conceptos de bolas y normas.
(a) $A = \{(x, y) \in \mathbb{R}^2 : \sqrt{x^2 + y^2} < 1\}$.
(b) $B = \{(x, y) \in \mathbb{R}^2 : x^2 + y^2 \le 1\}$.
(c) $C = \{(x, y) \in \mathbb{R}^2 : x > 0\}$.
**Pista:** ¿Puede identificar alguno/s de estos conjuntos como bolas abiertas o cerradas para cierta norma en $\mathbb{R}^2$?

### Problema 5

Dos usuarios de una plataforma de streaming calificaron 4 películas (en una escala de 0 a 5):
Usuario A: $a = (4, 4, 2, 0)$
Usuario B: $b = (2, 2, 1, 0)$
(a) Calcule la similitud coseno entre $a$ y $b$.
(b) Calcule la distancia euclidiana $||a - b||_2$.
(c) A partir de (a) y (b), explique por qué la similitud coseno es más adecuada que la distancia euclidiana para comparar el «gusto» de dos usuarios que califican con distinta «intensidad».

### Problema 6

Sea $u = (3, 4)$ una dirección (no unitaria) obtenida como «dirección principal» a partir de datos de (altura, peso) ya centrados. Sea $x = (6, -3)$ el dato centrado de una estudiante.
(a) Calcule $\text{proj}_u(x) = \frac{\langle x, u \rangle}{||u||_2^2} u$.
(b) Calcule el vector de error $e = x - \text{proj}_u(x)$.
(c) Verifique, calculando el producto interno correspondiente, que $e$ y $u$ son ortogonales.
(d) En el contexto de PCA, ¿qué representa $e$? ¿Qué le gustaría que ocurriera con $\sum ||e||^2$ al sumar sobre todos los estudiantes, y por qué?

### Problema Propuesto 1

Recuerde que, para dos vectores $x, y \in \mathbb{R}^n$,
$$\text{CosSim}(x, y) = \frac{\langle x, y \rangle}{||x||_2 ||y||_2} = \cos(\theta),$$
para algún valor de $\theta \in [0, \pi]$.
Responda:
(a) Si $\text{CosSim}(x, y) = 1$, ¿cómo se comparan las direcciones de $x$ y de $y$? Es decir, ¿cuál es el valor posible de $\theta \in [0, \pi]$?
(b) Si $\text{CosSim}(x, y) = -1$, ¿cómo se comparan las direcciones de $x$ y de $y$?
(c) Si $\text{CosSim}(x, y) = 0$, ¿cómo se comparan las direcciones de $x$ y de $y$?
(d) Si $\text{CosSim}(x, y) = \sqrt{2}/2$, ¿cómo se comparan las direcciones de $x$ y de $y$?

### Problema Propuesto 2

Sea $||\cdot|| : \mathbb{R}^n \to \mathbb{R}$ una norma. Demuestre que
$$d(x, y) = ||x - y||$$
para cualesquiera $x, y \in \mathbb{R}^n$ es una métrica.
**Pista:** Recuerde las condiciones con las que se define una norma y úselas para demostrar cada propiedad de la definición de métrica.

### Nota

> ¡Observe que con este ejercicio se prueba que toda norma induce una métrica!
