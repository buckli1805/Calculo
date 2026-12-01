# Clase 16: Multiplicadores de Lagrange y problemas de optimización generales.

**Cálculo para Ciencia de Datos**
Capítulo 3. Derivadas y Optimización.
Eduardo Cerpa
Instituto de Ingeniería Matemática y Computacional
Facultad de Matemáticas
Pontificia Universidad Católica de Chile
2do semestre 2026

## Objetivos de la Clase 16

1. Usar el método de los multiplicadores de Lagrange.

2. Resolver problemas de optimización generales en subconjuntos.

## Aplicación: solución de menor norma

Hay muchos contextos aplicados en donde queremos resolver un sistema lineal $Ax = b$ que tiene infinitas soluciones. Pensemos que buscamos $x \in \mathbb{R}^{n}$ pero conocemos $b \in \mathbb{R}^{m}$ con $m < n$ y la matriz $A \in M_{m\times n}$.

¿Cómo elegir una solución? Una opción es elegir una que optimice cierto criterio. En este caso se elige a la de menor norma.

Considere el problema de minimización con restricciones:

$$
\min_{x \in \mathbb{R}^{n}} \frac{1}{2}\Vert x \Vert^{2} \quad \text{sujeto a } Ax = b.
$$

Definimos:

$$
\mathcal{L}(x, \lambda) = \frac{1}{2}x^{T}x - \lambda^{T}(Ax - b).
$$

Las condiciones son:

$$
x - A^{T}\lambda = 0, \qquad Ax = b.
$$

Por tanto, $x = A^{T}\lambda$ y:

$$
AA^{T}\lambda = b.
$$

Si $AA^{T}$ es invertible:

$$
\lambda = (AA^{T})^{-1}b.
$$

Entonces la solución a nuestro problema *(Nota: "el problema a nuestro problema" en el original)* es:

$$
x_{*} = A^{T}(AA^{T})^{-1}b.
$$

Este vector satisface $Ax_{*} = b$ y tiene la menor norma euclídea entre todas las soluciones. Es la solución de menor energía o menor tamaño.

La fórmula $x^{*} = A^{T}(AA^{T})^{-1}b$ aparece en numerosos problemas:

* reconstrucción de imágenes;

* tomografía;

* procesamiento de señales;

* aprendizaje automático;

* problemas inversos.

Además, la matriz:

$$
A^{T}(AA^{T})^{-1}
$$

recibe el nombre de **pseudoinversa de Moore-Penrose**.

### Ejemplo: solución de menor norma

Resolvamos el sistema:

$$
x_{1} + x_{2} = 1.
$$

Como existen infinitas soluciones, buscamos la solución de menor norma. Aquí podemos escribir el sistema $Ax = b$ con:

$$
A = \begin{pmatrix} 1 & 1 \end{pmatrix}, \qquad b = 1.
$$

Entonces $AA^{T} = 2$ y:

$$
x_{*} = A^{T}(AA^{T})^{-1}b = \begin{pmatrix} 1 \\ 1 \end{pmatrix}\frac{1}{2} = \begin{pmatrix} 1/2 \\ 1/2 \end{pmatrix}.
$$

### Sistemas lineales

Aparece en muchos contextos diferentes el problema de resolver un sistema lineal:

$$
Ax = b.
$$

Cuando la solución es única se puede encontrar invirtiendo la matriz $A$, pero no siempre es el caso. En el curso hemos visto dos métodos para definir una única solución especial cuando no la hay o cuando hay infinitas:

* **Mínimos cuadrados:** $\min_{x}\Vert Ax - b \Vert^{2}$ cuando $Ax = b$ puede ser incompatible.

* **Norma mínima:** $\min_{x}\Vert x \Vert^{2}$ sujeto a $Ax = b$ cuando la igualdad debe cumplirse exactamente.

### Ejercicio

Encuentre los valores máximo y mínimo de:

$$
f(x,y) = 4x^{2} + 3xy + 2y^{2}
$$

sobre la recta:

$$
x + y = 5.
$$

1. Plantee la función de Lagrange.

2. Resuelva las ecuaciones de primer orden.

3. Analice si existen máximo y mínimo globales sobre la recta.

## Máximos y mínimos absolutos en regiones compactas

### Teorema de Weierstrass

Si $f: D \subset \mathbb{R}^{n} \rightarrow \mathbb{R}$ es continua y $D$ es cerrado y acotado, entonces $f$ alcanza un máximo absoluto y un mínimo absoluto en $D$.

Por lo tanto, para encontrar los extremos absolutos debemos buscar: **Puntos interiores + Puntos de la frontera**.

1. Estudiar los puntos críticos en el interior de $D$.

2. Estudiar los puntos críticos sobre la frontera de $D$.

3. Comparar todos los valores obtenidos.

El mayor valor corresponderá al máximo absoluto y el menor valor al mínimo absoluto.

### ¿Cómo estudiar cada parte?

Supongamos que queremos optimizar $f(x)$ sobre una región compacta $D$.

* **Interior de la región:**
  * Encontrar puntos críticos: $\nabla f(x) = 0$.
  * Utilizar la matriz Hessiana para clasificarlos.

* **Frontera de la región:**
  * Si la frontera está dada por $g(x) = 0$, entonces aplicar multiplicadores de Lagrange.

* **Comparación de candidatos:**
  * Finalmente, como $D$ es compacta, podemos estar seguros de que el mínimo y máximo se encuentran dentro de los candidatos que aparecieron en el análisis previo.

## Ejemplo: optimización sobre una región compacta

Encontrar los máximos y mínimos absolutos de:

$$
f(x,y) = xy
$$

sobre el disco unitario:

$$
D = \{(x,y) \in \mathbb{R}^{2} : x^{2} + y^{2} \le 1\}.
$$

**Estrategia:**

1. Analizar los puntos críticos en el interior.

2. Analizar la frontera mediante multiplicadores de Lagrange.

3. Comparar todos los valores obtenidos.

### Paso 1: existen máximos y mínimos absolutos

La función $f(x,y) = xy$ es continua. La región $D = \{(x,y) : x^{2} + y^{2} \le 1\}$ es cerrada y acotada. Por el teorema de Weierstrass:

> Existen un máximo absoluto y un mínimo absoluto.

Ahora debemos encontrarlos.

### Paso 2: análisis interior

Calculamos el gradiente:

$$
\nabla f(x,y) = \begin{pmatrix} y \\ x \end{pmatrix}.
$$

Un punto crítico interior satisface $\nabla f(x,y) = 0$. Luego $x = 0$, $y = 0$. Existe un único punto crítico interior: $(0,0)$.

#### Clasificación del punto interior

La matriz Hessiana es:

$$
H_{f} = \begin{pmatrix} 0 & 1 \\ 1 & 0 \end{pmatrix}.
$$

Sus valores propios son $1$ y $-1$ *(Nota: en el OCR de la diapositiva 14 aparece como* $1$ *y* $1$ *por omisión del signo menos; los valores propios de* $H_{f}$ *son* $1$ *y* $-1$*)*. La Hessiana es indefinida. Por tanto $(0,0)$ es un **punto silla**. Además, $f(0,0) = 0$.

### Paso 3: análisis en la frontera

La frontera del disco está dada por $x^{2} + y^{2} = 1$. Definimos:

$$
g(x,y) = x^{2} + y^{2} - 1.
$$

Aplicamos multiplicadores de Lagrange: $\nabla f = \lambda\nabla g$. Es decir:

$$
(y, x) = \lambda(2x, 2y).
$$

#### Sistema de Lagrange

Las ecuaciones son:

$$
y = 2\lambda x, \qquad x = 2\lambda y, \qquad x^{2} + y^{2} = 1.
$$

Multiplicando las dos primeras ecuaciones, $xy = 4\lambda^{2}xy$. Si $xy \neq 0$, $1 = 4\lambda^{2}$. Luego:

$$
\lambda = \pm\frac{1}{2}.
$$

*(Nota: si* $xy = 0$*, al sustituir* $x=0$ *o* $y=0$ *en las ecuaciones lineales se obtiene también la otra coordenada igual a* $0$*, lo cual no satisface* $x^{2} + y^{2} = 1$*).*

#### Caso 1: $\lambda = \frac{1}{2}$

Si $\lambda = \dfrac{1}{2}$, las ecuaciones dan $y = x$. Usando la restricción $x^{2} + y^{2} = 1$, obtenemos $2x^{2} = 1$. Por tanto:

$$
x = \pm\frac{1}{\sqrt{2}}.
$$

Los candidatos son $\left(\dfrac{1}{\sqrt{2}}, \dfrac{1}{\sqrt{2}}\right)$ y $\left(-\dfrac{1}{\sqrt{2}}, -\dfrac{1}{\sqrt{2}}\right)$. En ambos:

$$
f(x,y) = xy = \frac{1}{2}.
$$

#### Caso 2: $\lambda = -\frac{1}{2}$

Si $\lambda = -\dfrac{1}{2}$, entonces $y = -x$. La restricción da $2x^{2} = 1$. Luego:

$$
x = \pm\frac{1}{\sqrt{2}}.
$$

Los candidatos son $\left(\dfrac{1}{\sqrt{2}}, -\dfrac{1}{\sqrt{2}}\right)$ y $\left(-\dfrac{1}{\sqrt{2}}, \dfrac{1}{\sqrt{2}}\right)$. En ambos:

$$
f(x,y) = xy = -\frac{1}{2}.
$$

### Paso 4: comparación de valores

| Punto | $f(x,y)$ |
| :--- | :---: |
| $(0,0)$ | $0$ |
| $\left(\dfrac{1}{\sqrt{2}}, \dfrac{1}{\sqrt{2}}\right)$ | $\dfrac{1}{2}$ |
| $\left(-\dfrac{1}{\sqrt{2}}, -\dfrac{1}{\sqrt{2}}\right)$ | $\dfrac{1}{2}$ |
| $\left(\dfrac{1}{\sqrt{2}}, -\dfrac{1}{\sqrt{2}}\right)$ | $-\dfrac{1}{2}$ |
| $\left(-\dfrac{1}{\sqrt{2}}, \dfrac{1}{\sqrt{2}}\right)$ | $-\dfrac{1}{2}$ |

### Conclusión

El máximo absoluto es $\max_{x \in D} f(x) = \dfrac{1}{2}$ y se alcanza en $\left(\dfrac{1}{\sqrt{2}}, \dfrac{1}{\sqrt{2}}\right)$ y $\left(-\dfrac{1}{\sqrt{2}}, -\dfrac{1}{\sqrt{2}}\right)$.

El mínimo absoluto es $\min_{x \in D} f(x) = -\dfrac{1}{2}$ y se alcanza en $\left(\dfrac{1}{\sqrt{2}}, -\dfrac{1}{\sqrt{2}}\right)$ y $\left(-\dfrac{1}{\sqrt{2}}, \dfrac{1}{\sqrt{2}}\right)$.

#### Método general

* **Interior** $\longrightarrow \nabla f = 0, H_{f}$

* **Frontera** $\longrightarrow$ Multiplicadores de Lagrange

* **Comparar** todos los valores.