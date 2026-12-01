# Clase 13: Continuación Clasificación puntos críticos y Método del Gradiente

**Cálculo para Ciencia de Datos**
Capítulo 3. Derivadas y Optimización.
Eduardo Cerpa
Instituto de Ingeniería Matemática y Computacional
Facultad de Matemáticas
Pontificia Universidad Católica de Chile
2do semestre 2026

## Repaso de la clase anterior

En la clase anterior:

* Recordamos el Taylor de una variable.

* Dedujimos el Taylor de segundo orden para varias variables *(Nota: "variabas variables" en el original)*.

* Definimos la matriz Hessiana $H_{f}(x)$ *(Nota: "matrix Hessiana" en el original)*.

* Notamos que la clasificación de puntos críticos está asociada con el signo del término $h^{T}H_{f}(x)h$.

**Pregunta:** ¿Hay un criterio fácil de verificar?

## Objetivos de la Clase 13

1. Estudiar formas cuadráticas $h \rightarrow h^{T}H_{f}(x)h$.

2. Utilizar análisis espectral de la matriz Hessiana.

3. Clasificar puntos críticos.

4. Introducir el método del gradiente para buscar numéricamente puntos críticos.

## Taylor de segundo orden y formas cuadráticas

### Taylor de segundo orden para varias variables

Si consideramos una función $f:\mathbb{R}^{n}\rightarrow\mathbb{R}$, y dos vectores $x_{0}, h$ en $\mathbb{R}^{n}$, podemos hacer el mismo desarrollo que antes, con un poco más de cuidado al calcular las derivadas de segundo orden y llegamos a:

$$
f(x_{0}+h) \approx f(x_{0}) + \nabla f(x_{0})^{T}h + \frac{1}{2}h^{T}H_{f}(x_{0})h,
$$

que es válida para vectores $h$ con $\Vert h \Vert_{2}$ pequeño.

Para que esto sea válido necesitamos que la función tenga derivadas de primer orden $\dfrac{\partial f}{\partial x_{i}}$ y de segundo orden continuas $\dfrac{\partial^{2} f}{\partial x_{j}\partial x_{i}}$ en una bola $B(x_{0}, R)$ para algún $R > 0$.

### Taylor en un punto crítico

Si estamos en un punto crítico, entonces $\nabla f(x_{0}) = 0$, y el Taylor de segundo orden nos da:

$$
f(x_{0}+h) - f(x_{0}) \approx \frac{1}{2}h^{T}H_{f}(x_{0})h.
$$

Por tanto, para $h$ pequeño, el signo de $h^{T}H_{f}(x_{0})h$ determina si la función aumenta, disminuye o hace ambas cosas alrededor de $x_{0}$, lo que es crucial para poder definir si tenemos un mínimo, máximo o ninguno de ellos.

Esto nos lleva a estudiar cuándo expresiones del tipo $Q(x) = h^{T}H_{f}(x_{0})h$ tienen signo.

### Definición: Formas cuadráticas

Consideremos $Q$ una matriz simétrica de $n \times n$. La función:

$$
x \in \mathbb{R}^{n} \longmapsto x^{T}Qx \in \mathbb{R}
$$

se denomina una **forma cuadrática**.

Diremos que $Q$ es:

* **Definida positiva** si $x^{T}Qx > 0$ para todo $x \neq 0$.

* **Definida negativa** si $x^{T}Qx < 0$ para todo $x \neq 0$.

* **Indefinida** si $x^{T}Qx$ toma valores positivos y negativos.

### Interpretación mediante autovalores

Si $Q$ es simétrica, entonces podemos diagonalizarla y encontrar una matriz invertible $P$ y una matriz diagonal $\Lambda$ tales que:

$$
Q = P\Lambda P^{T}, \qquad \Lambda = \operatorname{diag}(\lambda_{1}, \dots, \lambda_{n}).
$$

Los $\lambda_{i}$ son los valores propios de $Q$ y las columnas de $P$ son los vectores propios, que forman una base de $\mathbb{R}^{n}$.

Para la forma cuadrática calculamos:

$$
x^{T}Qx = x^{T}P\Lambda P^{T}x = (P^{T}x)^{T}\Lambda(P^{T}x).
$$

Llamemos $y = P^{T}x$, entonces:

$$
x^{T}Qx = y^{T}\Lambda y = \sum_{i=1}^{n} \lambda_{i}y_{i}^{2}.
$$

Por tanto:

* $Q$ es **definida positiva** si todos los valores propios son estrictamente positivos.

* $Q$ es **definida negativa** si todos los valores propios son estrictamente negativos.

* $Q$ es **indefinida** si existen valores propios estrictamente positivos y estrictamente negativos.

## Criterio de segundo orden y ejemplos

### Criterio de segundo orden

Sea $x_{0}$ un punto crítico de una función $f$ que tiene sus derivadas de segundo orden continuas.

#### Clasificación

* Si $H_{f}(x_{0})$ es definida positiva, $x_{0}$ es un **mínimo local**.

* Si $H_{f}(x_{0})$ es definida negativa, $x_{0}$ es un **máximo local**.

* Si $H_{f}(x_{0})$ es indefinida, $x_{0}$ es un **punto silla**.

> Notar que si $H_{f}(x_{0})$ no tiene inversa, es decir, si $0$ es un valor propio, el criterio no permite concluir la naturaleza del punto crítico.

### Ejemplo 1: mínimo

Sea:

$$
f(x,y) = x^{2} + 2xy + 3y^{2}.
$$

Buscamos puntos críticos imponiendo $\nabla f(x,y) = 0$. Esto da $2x + 2y = 0$ y $2x + 6y = 0$. El único punto crítico es $(0,0)$. Vemos que la matriz Hessiana es constante:

$$
H_{f}(x,y) = \begin{pmatrix} 2 & 2 \\ 2 & 6 \end{pmatrix}.
$$

Tenemos que sus valores propios son $4 - 2\sqrt{2} > 0$ y $4 + 2\sqrt{2} > 0$. Por lo tanto, la matriz Hessiana es definida positiva y $(0,0)$ es un **mínimo local**.

### Ejemplo 2: clasificación de dos candidatos

Sea:

$$
f(x,y) = x^{3} - 3x + y^{2}.
$$

Buscamos puntos críticos imponiendo $\nabla f(x,y) = 0$. Esto da $3x^{2} - 3 = 0$ y $2y = 0$. Sus puntos críticos son $(1,0)$ y $(-1,0)$. Vemos que la matriz Hessiana es:

$$
H_{f}(x,y) = \begin{pmatrix} 6x & 0 \\ 0 & 2 \end{pmatrix}.
$$

* En $(1,0)$ los valores propios son $6$ y $2$, así que la matriz es definida positiva. Tenemos que $(1,0)$ es un **mínimo local**.

* En $(-1,0)$ los valores propios son $-6$ y $2$, así que la matriz es indefinida. Tenemos que $(-1,0)$ es un **punto silla**.

### Ejemplo 3: criterio inconcluso

Sea:

$$
f(x,y) = x^{4} + y^{4}.
$$

Buscamos puntos críticos imponiendo $\nabla f(x,y) = 0$. Esto da $4x^{3} = 0$ y $4y^{3} = 0$. El único punto crítico es $(0,0)$. Vemos que la matriz Hessiana es:

$$
H_{f}(0,0) = \begin{pmatrix} 0 & 0 \\ 0 & 0 \end{pmatrix}.
$$

El criterio de segundo orden es inconcluso. Sin embargo:

$$
f(x,y) \ge 0 = f(0,0),
$$

por lo que el origen es un **mínimo global estricto**.

> Hessiano singular (no invertible) no significa ausencia de extremo.

### Ejercicio

Clasifique los puntos críticos de:

$$
f(x,y) = x^{4} + y^{4} - 2x^{2} - 4y^{2}.
$$

1. Resuelva $\nabla f = 0$ y encuentre los puntos críticos.

2. Calcule la matriz Hessiana $H_{f}(x,y)$ *(Nota: "matrix Hessiana" en el original)*.

3. Evalúe la matriz Hessiana en cada candidato.

4. Determine cuáles son mínimos, máximos o puntos silla.

## Método de descenso del Gradiente

### Motivación e iteración

Dada una función $f:\mathbb{R}^{n}\rightarrow\mathbb{R}$ hemos:

* Definido los extremos locales y globales.

* Definido los puntos críticos si $f$ tiene primeras derivadas continuas para encontrar $\nabla f$.

* Encontrado un criterio para clasificar esos puntos críticos si $f$ tiene segundas derivadas continuas para encontrar $H_{f}$.

En muchas situaciones es imposible encontrar explícitamente los puntos críticos. ¿Qué podemos hacer?

Aprovecharemos la siguiente propiedad del gradiente: $-\nabla f(x_{0})$ apunta en la dirección de mayor decrecimiento si estamos parados en $(x_{0}, f(x_{0}))$. Esto quiere decir que si nos movemos desde $x_{0}$ en la dirección de $-\nabla f(x_{0})$, podríamos llegar a un nuevo punto $x_{1}$ en donde $f(x_{1}) \le f(x_{0})$.

¿Cuánto nos podemos mover? Debemos elegir $\alpha$ para definir:

$$
x_{1} = x_{0} - \alpha\nabla f(x_{0}).
$$

Partimos de un punto inicial $x_{0}$ que no tiene por qué ser un punto crítico. Es cualquier vector de $\mathbb{R}^{n}$. Generaremos una secuencia de vectores $x_{k}$ en $\mathbb{R}^{n}$ con el objetivo de ir acercándonos a un mínimo de $f$.

Definimos:

$$
x_{1} = x_{0} - \alpha_{0}\nabla f(x_{0}),
$$

y luego sucesivamente:

$$
x_{k+1} = x_{k} - \alpha_{k}\nabla f(x_{k}).
$$

En cada iteración:

1. evaluamos la función y el gradiente;

2. construimos la dirección $-\nabla f(x_{k})$;

3. elegimos un tamaño de paso $\alpha_{k}$;

4. actualizamos los parámetros.

> El gradiente es perpendicular a las curvas de nivel y apunta hacia la dirección de máximo crecimiento de $f$. El gradiente negativo apunta hacia la dirección de mayor decrecimiento de $f$.

### El tamaño del paso importa

El parámetro $\alpha_{k}$ controla cuánto avanzamos:

* $\alpha_{k}$ **muy pequeño**: descenso estable, pero lento.

* $\alpha_{k}$ **adecuado**: progreso rápido hacia el mínimo.

* $\alpha_{k}$ **muy grande**: oscilación o divergencia.

La dirección puede ser correcta y el paso incorrecto.

### Ejemplo de análisis exacto en una variable

Sea:

$$
f(x) = \frac{1}{2}ax^{2} - bx, \qquad a > 0.
$$

Sabemos que el gráfico es una parábola que abre hacia arriba. Además, el mínimo se alcanza en el vértice dado por $x_{*} = b/a$ y $f^{\prime}(x) = ax - b$.

La iteración del método del Gradiente con paso constante $\alpha_{k} = \alpha > 0$ es:

$$
x_{k+1} = x_{k} - \alpha(ax_{k} - b).
$$

En este caso sencillo podemos saber qué tan lejos estamos en cada paso del punto crítico:

$$
x_{k+1} - x_{*} = (1 - \alpha a)(x_{k} - x_{*}) = (1 - \alpha a)^{2}(x_{k-1} - x_{*}).
$$

Es decir:

$$
x_{k+1} - x_{*} = (1 - \alpha a)^{k+1}(x_{0} - x_{*}).
$$

#### ¿Existe convergencia?

Esa secuencia de números reales $x_{k}$ converge a $x_{*}$ si y solo si $\vert 1 - \alpha a \vert < 1$, pero además podemos distinguir distintos casos:

* Si $0 < \alpha < 1/a$, entonces hay un acercamiento sin cambiar de lado;

* Si $\alpha = 1/a$, entonces llegamos al mínimo en un paso;

* Si $1/a < \alpha < 2/a$, entonces hay un acercamiento oscilatorio;

* Si $\alpha = 2/a$, entonces hay oscilación sin convergencia;

* Si $2/a < \alpha$, entonces el algoritmo diverge.

La convergencia depende fuertemente del valor de la curvatura $a = f^{\prime\prime}(x)$. Si $f$ es más convexa (mayor valor de $a$), entonces voy a requerir menor paso $\alpha$.

### Descenso de gradiente para mínimos cuadrados

Recordemos el problema: nos damos una matriz $A \in M_{m\times n}(\mathbb{R})$ *(Nota: "matrix" en el original)* y un vector $b \in \mathbb{R}^{m}$ tal que el sistema $Ax = b$ no tiene solución. Buscamos una solución aproximada.

Definimos la función de error $E:\mathbb{R}^{n}\rightarrow\mathbb{R}$ como:

$$
E(x) = \Vert Ax - b \Vert_{2}^{2}.
$$

Buscaremos el vector $x \in \mathbb{R}^{n}$ que minimice el error, es decir, planteamos un problema de minimización:

$$
\min_{x \in \mathbb{R}^{n}} E(x).
$$

Sabemos que $\nabla E(x) = 2A^{T}(Ax - b)$, así que la iteración del descenso del Gradiente es:

$$
x_{k+1} = x_{k} - 2\alpha A^{T}(Ax_{k} - b).
$$

### Ejemplo: descenso de gradiente desde $(0,0)$

Consideremos la función de pérdida:

$$
E(x,y) = 3(x - 1)^{2} + 2\left(y - \frac{1}{2}\right)^{2} + \frac{3}{2}.
$$

Su gradiente es:

$$
\nabla E(x,y) = \left(6(x - 1), 4\left(y - \frac{1}{2}\right)\right).
$$

Con tamaño de paso $\alpha = 0.1$, la iteración es:

$$
\begin{aligned} x_{k+1} &= x_{k} - 0.6(x_{k} - 1) = 0.4x_{k} + 0.6, \\ y_{k+1} &= y_{k} - 0.4\left(y_{k} - \frac{1}{2}\right) = 0.6y_{k} + 0.2. \end{aligned}
$$

Partimos desde $(x_{0}, y_{0}) = (0,0)$.

#### Las primeras diez iteraciones

| $k$ | $x_{k}$ | $y_{k}$ | $E(x_{k}, y_{k})$ | 
| :---: | :---: | :---: | :---: | 
| $0$ | $0.000000$ | $0.000000$ | $5.000000$ | 
| $1$ | $0.600000$ | $0.200000$ | $2.160000$ | 
| $2$ | $0.840000$ | $0.320000$ | $1.641600$ | 
| $3$ | $0.936000$ | $0.392000$ | $1.535616$ | 
| $4$ | $0.974400$ | $0.435200$ | $1.510364$ | 
| $5$ | $0.989760$ | $0.461120$ | $1.503338$ | 
| $6$ | $0.995904$ | $0.476672$ | $1.501139$ | 
| $7$ | $0.998362$ | $0.486003$ | $1.500400$ | 
| $8$ | $0.999345$ | $0.491602$ | $1.500142$ | 
| $9$ | $0.999738$ | $0.494961$ | $1.500051$ | 
| $10$ | $0.999895$ | $0.496977$ | $1.500018$ | 

El minimizador y el valor mínimo son:

$$
(x_{*}, y_{*}) = \left(1, \frac{1}{2}\right), \qquad E_{\min} = \frac{3}{2}.
$$

*(Las diapositivas 24 y 25 muestran respectivamente la trayectoria de los iterados cruzando las elipses de nivel hacia el mínimo* $(1, 1/2)$ *y la curva de evolución de la pérdida disminuyendo monótonamente hacia* $E_{\min} = 1.5$*).*

#### Convergencia exacta del ejemplo

Las recurrencias pueden resolverse explícitamente:

$$
x_{k+1} - 1 = 0.4(x_{k} - 1), \qquad y_{k+1} - \frac{1}{2} = 0.6\left(y_{k} - \frac{1}{2}\right).
$$

Como $(x_{0}, y_{0}) = (0,0)$,

$$
x_{k} = 1 - 0.4^{k}, \qquad y_{k} = \frac{1}{2}(1 - 0.6^{k}).
$$

Por tanto,

$$
E(x_{k}, y_{k}) - \frac{3}{2} = 3(0.4)^{2k} + \frac{1}{2}(0.6)^{2k}.
$$

En consecuencia,

$$
(x_{k}, y_{k}) \longrightarrow \left(1, \frac{1}{2}\right), \qquad E(x_{k}, y_{k}) \longrightarrow \frac{3}{2}.
$$

### Ejercicio

Considere:

$$
f(x,y) = x^{2} + 4y^{2}.
$$

1. Escriba la iteración de descenso de gradiente.

2. Use $(x_{0}, y_{0}) = (2, 1)$ y $\alpha = 0.1$ para calcular dos iteraciones.

3. Analice qué ocurre si $\alpha = 0.3$.

## Resumen

En un punto crítico, el signo de $h^{T}H_{f}h$ determina la geometría local:

* Hessiano es definido positivo cuando se trata de un mínimo local;

* Hessiano es definido negativo cuando se trata de un máximo local;

* Hessiano es indefinido cuando se trata de un punto silla;

* El criterio puede ser inconcluso cuando el Hessiano es no invertible (si $0$ es valor propio);

* Introdujimos el método del descenso del gradiente para aproximar los extremos de una función.