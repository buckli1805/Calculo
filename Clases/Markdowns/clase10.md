# Clase 10: Un ejemplo integrador de conceptos

**Cálculo para Ciencia de Datos**
Capítulo 3. Derivadas y Optimización.
Eduardo Cerpa
Instituto de Ingeniería Matemática y Computacional
Facultad de Matemáticas
Pontificia Universidad Católica de Chile
2do semestre 2026

## Repaso de la clase anterior

En la clase anterior:

* Recordamos la regla de la cadena en su forma matricial:

  $$
  D(g \circ f)(x) = Dg(f(x))Df(x).
  $$

* Hicimos explícita la fórmula por coordenadas.

* Introdujimos la fórmula árbol computacional.

* Producto matricial, fórmula coordenada y árbol computacional son tres representaciones del mismo cálculo.

* Vimos ejercicios y ejemplos.

**Hoy veremos:** un ejemplo integrador de conceptos que requiere el uso de la Regla de la Cadena.

## Aplicación: sistemas lineales sin solución

### Planteamiento con sensores

**Situación:** recibimos señales (luz, sonido o de otro tipo) de dos fuentes distintas. Para percibirlas contamos con tres sensores. Queremos usar la información de los sensores para determinar la intensidad de ambas fuentes.

Queremos así estimar dos cantidades desconocidas:

* $x =$ intensidad de la fuente 1,
* $y =$ intensidad de la fuente 2,

para lo que podemos usar tres sensores que miden:

$$
s_{1} = x + y, \qquad s_{2} = x - y, \qquad s_{3} = x.
$$

En ausencia de ruido, las mediciones son $s_{1} = \dfrac{3}{2}$, $s_{2} = \dfrac{1}{2}$, $s_{3} = 1$. Por tanto, obtenemos el sistema:

$$
\begin{cases}
x + y = \dfrac{3}{2}, \\
x - y = \dfrac{1}{2}, \\
x = 1.
\end{cases}
$$

*(Nota: en la diapositiva 4 aparece una errata tipográfica* $x - y = \frac{7}{2}$ *en el sistema, inconsistente con* $s_{2} = \frac{1}{2}$ *y la solución exacta; se mantiene el valor correcto* $\frac{1}{2}$ *conforme al texto de las diapositivas 4 y 5).*

Este sistema tiene la solución exacta:

$$
(x_{0}, y_{0}) = \left(1, \frac{1}{2}\right).
$$

### Efecto de una perturbación

Las perturbaciones, errores, o inexactitud de los sensores son elementos que siempre hay que considerar en problemas reales. Supongamos ahora que el tercer sensor introduce un pequeño error $\epsilon$.

El sistema perturbado es:

$$
\begin{cases}
x + y = \dfrac{3}{2}, \\
x - y = \dfrac{1}{2}, \\
x = 1 + \epsilon.
\end{cases}
$$

Las dos primeras ecuaciones implican $x = 1$, $y = \dfrac{1}{2}$. Pero la tercera exige $x = 1 + \epsilon$.

Por tanto, para todo $\epsilon \neq 0$, el sistema perturbado no tiene solución exacta. Una perturbación arbitrariamente pequeña puede destruir la compatibilidad exacta del sistema. ¿Qué podemos hacer? Un error o perturbación pequeña no debería *(Nota: "derbería" en el original)* dejarnos sin conocer la solución, aunque sea aproximadamente.

### Formulación matricial general

El ejemplo anterior se puede escribir más generalmente como sigue. Consideremos un sistema lineal:

$$
Ax = b,
$$

donde $A \in M_{m\times n}(\mathbb{R})$, $x \in \mathbb{R}^{n}$, $b \in \mathbb{R}^{m}$.

Supongamos que el sistema no tiene solución, es decir que:

$$
Ax \neq b \quad \text{para todo } x \in \mathbb{R}^{n}.
$$

Si escribimos $x = (x_{1}, x_{2}, \dots, x_{n})$, entonces podemos ver que el vector resultante $Ax$ es una combinación lineal de las $n$ columnas de $A$. En efecto:

$$
Ax = x_{1}\operatorname{col}_{1}(A) + x_{2}\operatorname{col}_{2}(A) + \dots + x_{n}\operatorname{col}_{n}(A).
$$

El que el sistema no tenga solución significa que el vector $b \in \mathbb{R}^{m}$ no pertenece al espacio generado por las $n$ columnas de la matriz *(Nota: "matrix" en el original)* $A$.

¿Podemos encontrar un vector $x$, que si bien no puede ser solución (porque asumimos que el sistema no tiene solución), pueda ser una solución aproximada?

## Buscar una solución aproximada

Nos damos entonces una matriz $A \in M_{m\times n}(\mathbb{R})$ y un vector $b \in \mathbb{R}^{m}$ tal que el sistema $Ax = b$ no tiene solución.

Para cada vector $x \in \mathbb{R}^{n}$ definimos el vector:

$$
r(x) = (Ax - b) \in \mathbb{R}^{m}
$$

que puede denominarse **residual** y que entrega el error cometido al utilizar $x$ como solución aproximada. Una forma natural de medir su tamaño es:

$$
\Vert r(x) \Vert_{2}^{2} = \Vert Ax - b \Vert_{2}^{2}.
$$

Definimos la **función de error** $E:\mathbb{R}^{n}\rightarrow\mathbb{R}$ como:

$$
E(x) = \Vert Ax - b \Vert_{2}^{2}.
$$

Buscaremos el vector $x \in \mathbb{R}^{n}$ que minimice el error, es decir, planteamos un problema de minimización:

$$
\min_{x \in \mathbb{R}^{n}} E(x).
$$

Este es nuestro problema aproximado.

## La función de error como composición y cálculo de su gradiente

### Descomposición en etapas

Podemos descomponer la función de error en dos etapas. Primero consideramos:

$$
r(x) = Ax - b
$$

y luego la función norma al cuadrado $q:\mathbb{R}^{m}\rightarrow\mathbb{R}$ definida por:

$$
q(u) = \Vert u \Vert_{2}^{2}.
$$

De esta forma podemos ver que se tiene:

$$
E(x) = q(r(x)).
$$

La composición la podemos representar con el diagrama:

$$
x \longmapsto r(x) = Ax - b \longmapsto q(r) = \Vert r \Vert_{2}^{2}.
$$

Podemos así calcular sus derivadas utilizando la regla de la cadena de varias variables.

### Árbol computacional de la función de error

*(Representación del árbol computacional de la diapositiva 9)*:

$$
x \xrightarrow{Dr(x) = A} r(x) = Ax - b \xrightarrow{Dq(r) = 2r^{T}} q(r) = \Vert r \Vert_{2}^{2}
$$

Por la regla de la cadena:

$$
DE(x) = Dq(r(x))Dr(x),
$$

$$
DE(x) = 2(Ax - b)^{T}A.
$$

Como $E:\mathbb{R}^{n}\rightarrow\mathbb{R}$ es una función escalar, su jacobiana es un vector gradiente. Ocupemos que $\nabla E(x) = DE(x)^{T}$ y la igualdad entre matrices $(AB)^{T} = B^{T}A^{T}$ para obtener:

$$
\nabla E(x) = 2A^{T}(Ax - b).
$$

Veamos en detalle cómo se calculan las matrices jacobianas de $r$ y de $q$.

### Derivada de la norma cuadrática y de $r(x)$

Consideremos:

$$
q(u) = \Vert u \Vert_{2}^{2} = u_{1}^{2} + \dots + u_{m}^{2}.
$$

Para encontrar su gradiente, calculamos $\dfrac{\partial q}{\partial u_{i}}(u) = 2u_{i}$ y así vemos que:

$$
\nabla q(u) = 2u.
$$

Por tanto, su matriz jacobiana, representada como matriz fila, es:

$$
Dq(u) = 2u^{T}.
$$

Por otro lado debemos trabajar ahora con $r(x) = Ax - b$, para lo que debemos escribir cada función componente $r_{i}(x)$. Tenemos:

$$
r_{i}(x) = \sum_{k=1}^{n} a_{ik}x_{k} - b_{i}.
$$

Vemos que las derivadas parciales son $\dfrac{\partial r_{i}}{\partial x_{j}}(x) = a_{ij}$, por lo que finalmente llegamos a la matriz jacobiana:

$$
Dr(x) = A.
$$

### Gradiente de la función de error

Por la regla de la cadena:

$$
\begin{aligned}
DE(x) &= Dq(r(x))Dr(x) \\
&= 2r(x)^{T}A \\
&= 2(Ax - b)^{T}A.
\end{aligned}
$$

Como $DE(x)$ es una matriz fila y el gradiente se representa como columna, $\nabla E(x) = DE(x)^{T}$. En consecuencia:

$$
\nabla E(x) = 2A^{T}(Ax - b).
$$

## Ecuaciones normales e interpretación geométrica

### Ecuaciones normales

Hemos planteado un problema de minimización de la función $E = E(x)$. Como veremos un poco más adelante, usaremos un criterio para buscar puntos críticos con la esperanza de encontrar mínimos y máximos. Por eso hemos calculado el gradiente de $E$.

Para encontrar un punto crítico exigimos $\nabla E(x) = 0$. Como $\nabla E(x) = 2A^{T}(Ax - b)$, obtenemos:

$$
A^{T}(Ax - b) = 0.
$$

Equivalentemente:

$$
A^{T}Ax = A^{T}b.
$$

Estas ecuaciones se denominan **ecuaciones normales**. Notemos que esta expresión nos entrega un sistema lineal en donde $(A^{T}A)$ es una matriz de $n \times n$ y $A^{T}b$ es un vector de $\mathbb{R}^{n}$.

### Interpretación geométrica

La condición $A^{T}(Ax - b) = 0$ significa que el residual $r = Ax - b$ es ortogonal a todas las columnas de $A$.

Por tanto, $Ax$ es la **proyección ortogonal** de $b$ sobre:

$$
\operatorname{Col}(A) = \langle\{\operatorname{col}_{1}(A), \operatorname{col}_{2}(A), \dots, \operatorname{col}_{n}(A)\}\rangle,
$$

el espacio generado por las columnas de $A$. *(En la figura de la diapositiva 14 se muestra el vector $b$, su proyección $Ax_{*}$ sobre el subespacio $\operatorname{Col}(A)$ y el vector residual $b - Ax_{*}$ perpendicular a $\operatorname{Col}(A)$, cumpliendo $A^{T}(Ax_{*} - b) = 0$).*

Resolver por mínimos cuadrados siempre tiene al menos una solución ya que equivale a:

1. Proyectar $b$ sobre el espacio generado por las columnas de $A$.
2. Escribir esa proyección como una combinación lineal de las columnas de la matriz $A$. Este paso, si las columnas de $A$ son linealmente dependientes, da más de una solución.

## Resolución del ejemplo inicial

### Volvamos al ejemplo

Con los datos ya definidos, la función de error es:

$$
E(x,y) = \left(x + y - \frac{3}{2}\right)^{2} + \left(x - y - \frac{1}{2}\right)^{2} + (x - 1 - \epsilon)^{2}.
$$

Planteamos entonces el problema aproximado como:

$$
\min_{(x,y) \in \mathbb{R}^{2}} E(x,y).
$$

En forma matricial tenemos:

$$
E_{\epsilon}(z) = \Vert Az - b_{\epsilon} \Vert_{2}^{2},
$$

donde:

$$
A = \begin{pmatrix} 1 & 1 \\ 1 & -1 \\ 1 & 0 \end{pmatrix}, \qquad b_{\epsilon} = \begin{pmatrix} 3/2 \\ 1/2 \\ 1+\epsilon \end{pmatrix}.
$$

### Solución de mínimos cuadrados

Al aplicar el método descrito llegamos a las ecuaciones normales $A^{T}Ax = A^{T}b_{\epsilon}$. En este ejemplo:

$$
A^{T}A = \begin{pmatrix} 3 & 0 \\ 0 & 2 \end{pmatrix}, \qquad A^{T}b_{\epsilon} = \begin{pmatrix} 3 + \epsilon \\ 1 \end{pmatrix}.
$$

Para dejar clara la dependencia de $\epsilon$, denotamos la solución del sistema de las ecuaciones normales como:

$$
x_{\epsilon} = 1 + \frac{\epsilon}{3}, \qquad y_{\epsilon} = \frac{1}{2}.
$$

Esta es la solución que minimiza el error cuadrático total.

### ¿Se parece a la solución original?

La solución exacta del sistema sin perturbación era:

$$
\begin{pmatrix} x_{0} \\ y_{0} \end{pmatrix} = \begin{pmatrix} 1 \\ 1/2 \end{pmatrix},
$$

mientras que la solución aproximada del sistema perturbado es:

$$
\begin{pmatrix} x_{\epsilon} \\ y_{\epsilon} \end{pmatrix} = \begin{pmatrix} 1 + \epsilon/3 \\ 1/2 \end{pmatrix}.
$$

Por tanto:

$$
\begin{pmatrix} x_{0} \\ y_{0} \end{pmatrix} - \begin{pmatrix} x_{\epsilon} \\ y_{\epsilon} \end{pmatrix} = \begin{pmatrix} -\epsilon/3 \\ 0 \end{pmatrix}, \qquad \left\Vert \begin{pmatrix} x_{\epsilon} \\ y_{\epsilon} \end{pmatrix} - \begin{pmatrix} x_{0} \\ y_{0} \end{pmatrix} \right\Vert_{2} = \frac{\vert \epsilon \vert}{3}.
$$

En consecuencia:

$$
\begin{pmatrix} x_{\epsilon} \\ y_{\epsilon} \end{pmatrix} \longrightarrow \begin{pmatrix} x_{0} \\ y_{0} \end{pmatrix} \quad \text{cuando } \epsilon \longrightarrow 0.
$$

## Conclusión y Resumen

### Conclusión

* Para un sistema posiblemente incompatible $Ax = b$, reemplazamos la búsqueda de una solución exacta por $\min_{x}\Vert Ax - b \Vert_{2}^{2}$.
* La regla de la cadena entrega $\nabla E(x) = 2A^{T}(Ax - b)$.
* Los puntos críticos satisfacen $A^{T}Ax = A^{T}b$.
* La solución de mínimos cuadrados es la mejor aproximación de $b$ mediante un vector de la forma $Ax$.

### Resumen

* Vimos una aplicación a un sistema que no tiene solución, planteando un problema de minimización del error.
* Practicamos Regla de la Cadena.
* Estamos viendo que la condición $\nabla f(x) = 0$ es importante para buscar mínimos y máximos de funciones diferenciables.