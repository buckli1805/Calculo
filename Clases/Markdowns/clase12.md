# Clase 12: Taylor de segundo orden y matriz Hessiana

**Cálculo para Ciencia de Datos**
Capítulo 3. Derivadas y Optimización.
Eduardo Cerpa
Instituto de Ingeniería Matemática y Computacional
Facultad de Matemáticas
Pontificia Universidad Católica de Chile
2do semestre 2026

## Repaso de la clase anterior

En la clase anterior:

* Definimos lo que son extremos locales y globales.

* Encontramos candidatos a extremos resolviendo $\nabla f(x_{0}) = 0$.

* Pero un punto crítico puede ser mínimo, máximo o silla.

**Pregunta:** ¿Qué información adicional describe la curvatura de la función?

## Objetivos de la Clase 12

1. Introducir la aproximación de Taylor de segundo orden.

2. Definir la matriz Hessiana.

3. Interpretar formas cuadráticas.

4. Clasificar puntos críticos.

## Taylor en una variable

Si $f:\mathbb{R}\rightarrow\mathbb{R}$ es dos veces derivable en $x = x_{0}$, entonces para $h$ pequeño podemos usar la aproximación:

$$
f(x_{0}+h) \approx f(x_{0}) + f^{\prime}(x_{0})h + \frac{1}{2}f^{\prime\prime}(x_{0})h^{2}.
$$

Si $x_{0}$ es un punto crítico, es decir, $f^{\prime}(x_{0}) = 0$, entonces tenemos:

$$
f(x_{0}+h) - f(x_{0}) \approx \frac{1}{2}f^{\prime\prime}(x_{0})h^{2}.
$$

Por tanto:

* $f^{\prime\prime}(x_{0}) > 0$ implica que $f(x_{0}+h) - f(x_{0}) > 0$ para todo $h$ pequeño. Esto quiere decir que $x_{0}$ es un mínimo local.

* $f^{\prime\prime}(x_{0}) < 0$ implica que $f(x_{0}+h) - f(x_{0}) < 0$ para todo $h$ pequeño. Esto quiere decir que $x_{0}$ es un máximo local.

* $f^{\prime\prime}(x_{0}) = 0$ no nos da información del punto crítico.

## Derivadas de orden superior en varias variables

Necesitamos formalizar lo que son las derivadas de orden superior, ya que serán necesarias para aplicar aproximaciones de Taylor y fundamentales para tener criterios de tipo "segunda derivada".

Si tenemos una función $f:\mathbb{R}^{n}\rightarrow\mathbb{R}$ podemos intentar calcularle su derivada parcial con respecto a cualquiera de sus $n$ variables. Si existe la derivada parcial con respecto a $x_{i}$, la hemos denotado por:

$$
\frac{\partial f}{\partial x_{i}}(x).
$$

Obtenemos así una nueva función de $n$ variables, así que también la podemos intentar derivar con respecto a cualquiera de sus variables. Si existe la derivada parcial con respecto a $x_{j}$, la hemos denotado por:

$$
\frac{\partial^{2} f}{\partial x_{j}\partial x_{i}}(x).
$$

Así sucesivamente podemos definir, si existen, las derivadas de orden $3$ o superior.

## Taylor de segundo orden para dos variables

*(Ojo: el cálculo general no es más difícil pero requiere más notación que puede confundir).*

Consideremos una función diferenciable $f:\mathbb{R}^{2}\rightarrow\mathbb{R}$ que además tenga derivadas de orden dos que sean continuas y fijemos un punto $(x_{0},y_{0}) \in \mathbb{R}^{2}$ y un desplazamiento $(h,k) \in \mathbb{R}^{2}$.

Normalicemos el vector $(h, k)$ y lo llamamos $u = (h,k) / \Vert (h,k) \Vert_{2}$. También usaremos por simplicidad $u = (u_{1}, u_{2})$.

Ahora definamos la función de una variable:

$$
\varphi(t) = f(x_{0} + tu_{1}, y_{0} + tu_{2}).
$$

Notemos que $\varphi(0) = f(x_{0}, y_{0})$.

### Primera derivada de $\varphi(t)$

Por la regla de la cadena en varias variables:

$$
\varphi^{\prime}(t) = Df(x_{0} + tu_{1}, y_{0} + tu_{2})u.
$$

Como $f$ es escalar, $Df(x,y) = \nabla f(x,y)^{T}$. Por tanto:

$$
\varphi^{\prime}(t) = \nabla f(x_{0} + tu_{1}, y_{0} + tu_{2})^{T}u = \nabla f(x_{0} + tu_{1}, y_{0} + tu_{2}) \cdot u.
$$

En particular:

$$
\varphi^{\prime}(0) = \nabla f(x_{0}, y_{0}) \cdot u.
$$

### Segunda derivada de $\varphi(t)$

Desarrollemos la fórmula para la derivada:

$$
\varphi^{\prime}(t) = \frac{\partial f}{\partial x}(x_{0} + tu_{1}, y_{0} + tu_{2})u_{1} + \frac{\partial f}{\partial y}(x_{0} + tu_{1}, y_{0} + tu_{2})u_{2}.
$$

Ahora derivemos para encontrar la segunda derivada:

$$
\begin{aligned} \varphi^{\prime\prime}(t) &= u_{1}\nabla\left(\frac{\partial f}{\partial x}\right)(x_{0} + tu_{1}, y_{0} + tu_{2}) \cdot u + u_{2}\nabla\left(\frac{\partial f}{\partial y}\right)(x_{0} + tu_{1}, y_{0} + tu_{2}) \cdot u \\ &= u_{1}\left(\frac{\partial^{2} f}{\partial x^{2}}(x_{0} + tu_{1}, y_{0} + tu_{2})u_{1} + \frac{\partial^{2} f}{\partial y\partial x}(x_{0} + tu_{1}, y_{0} + tu_{2})u_{2}\right) \\ &\quad + u_{2}\left(\frac{\partial^{2} f}{\partial x\partial y}(x_{0} + tu_{1}, y_{0} + tu_{2})u_{1} + \frac{\partial^{2} f}{\partial y^{2}}(x_{0} + tu_{1}, y_{0} + tu_{2})u_{2}\right) \end{aligned}
$$

¡Aparecen las segundas derivadas parciales!

$$
\varphi^{\prime\prime}(0) = \frac{\partial^{2} f}{\partial x^{2}}(x_{0}, y_{0})u_{1}^{2} + \frac{\partial^{2} f}{\partial y\partial x}(x_{0}, y_{0})u_{1}u_{2} + \frac{\partial^{2} f}{\partial x\partial y}(x_{0}, y_{0})u_{1}u_{2} + \frac{\partial^{2} f}{\partial y^{2}}(x_{0}, y_{0})u_{2}^{2}
$$

## PAUSA: Definición de Matriz Hessiana

Para $f:\mathbb{R}^{n}\rightarrow\mathbb{R}$ ya introducimos su gradiente $\nabla f$ que agrupa las primeras derivadas parciales.

¿Quién juega el rol de las segundas derivadas? La **matriz Hessiana** *(Nota: "matrix Hessiana" en el original)*.

Sea $f:\mathbb{R}^{n}\rightarrow\mathbb{R}$ con derivadas parciales de segundo orden. Definimos la matriz Hessiana de la función $f$ en el punto $x$ como:

$$
H_{f}(x) = \left(\frac{\partial^{2} f}{\partial x_{i}\partial x_{j}}(x)\right)_{i,j=1}^{n}.
$$

En dos variables:

$$
H_{f}(x,y) = \begin{pmatrix} f_{xx}(x,y) & f_{xy}(x,y) \\ f_{yx}(x,y) & f_{yy}(x,y) \end{pmatrix}.
$$

De un resultado teórico se sabe que si las derivadas parciales segundas son continuas, entonces:

$$
\frac{\partial^{2} f}{\partial x_{i}\partial x_{j}}(x) = \frac{\partial^{2} f}{\partial x_{j}\partial x_{i}}(x),
$$

y la matriz Hessiana es **simétrica**.

## Desarrollo final de Taylor de segundo orden

### Taylor de segundo orden para dos variables

Aplicamos Taylor de una variable a $\varphi$ cerca de $t = 0$:

$$
\varphi(t) \approx \varphi(0) + t\varphi^{\prime}(0) + \frac{t^{2}}{2}\varphi^{\prime\prime}(0).
$$

Sustituyendo los valores calculados:

$$
\begin{aligned} f(x_{0} + tu_{1}, y_{0} + tu_{2}) &\approx f(x_{0}, y_{0}) + t\nabla f(x_{0}, y_{0}) \cdot u \\ &\quad + \frac{t^{2}}{2}\left(\frac{\partial^{2} f}{\partial x^{2}}(x_{0}, y_{0})u_{1}^{2} + \frac{\partial^{2} f}{\partial y\partial x}(x_{0}, y_{0})u_{1}u_{2} + \frac{\partial^{2} f}{\partial x\partial y}(x_{0}, y_{0})u_{1}u_{2} + \frac{\partial^{2} f}{\partial y^{2}}(x_{0}, y_{0})u_{2}^{2}\right) \end{aligned}
$$

Notemos que esta última línea es exactamente $\dfrac{1}{2}tu^{T}H_{f}(x_{0}, y_{0})tu$. Luego:

$$
f(x_{0} + tu_{1}, y_{0} + tu_{2}) \approx f(x_{0}, y_{0}) + t\nabla f(x_{0}, y_{0}) \cdot u + \frac{1}{2}tu^{T}H_{f}(x_{0}, y_{0})tu.
$$

Finalmente tomamos $t = \Vert (h,k) \Vert_{2}$, con lo que $tu = (h,k)$ y llegamos a:

$$
f(x_{0} + h, y_{0} + k) \approx f(x_{0}, y_{0}) + \nabla f(x_{0}, y_{0}) \cdot \begin{pmatrix} h \\ k \end{pmatrix} + \frac{1}{2}\begin{pmatrix} h & k \end{pmatrix} H_{f}(x_{0}, y_{0}) \begin{pmatrix} h \\ k \end{pmatrix}.
$$

### Taylor de segundo orden para varias variables

Si consideramos ahora una función $f:\mathbb{R}^{n}\rightarrow\mathbb{R}$, y dos vectores $x_{0}, h$ en $\mathbb{R}^{n}$, podemos hacer el mismo desarrollo que antes, con un poco más de cuidado al calcular las derivadas de segundo orden y llegamos a:

$$
f(x_{0} + h) \approx f(x_{0}) + \nabla f(x_{0})^{T}h + \frac{1}{2}h^{T}H_{f}(x_{0})h,
$$

que es válida para vectores $h$ con $\Vert h \Vert_{2}$ pequeño.

### Taylor en un punto crítico

Si estamos en un punto crítico, entonces $\nabla f(x_{0}) = 0$, y el Taylor de segundo orden nos da:

$$
f(x_{0} + h) - f(x_{0}) \approx \frac{1}{2}h^{T}H_{f}(x_{0})h.
$$

Por tanto, para $h$ pequeño, el signo de $h^{T}H_{f}(x_{0})h$ determina si la función aumenta, disminuye o hace ambas cosas alrededor de $x_{0}$, lo que es crucial para poder definir si tenemos un mínimo, máximo o ninguno de ellos.

Esto nos lleva a estudiar cuándo expresiones del tipo $Q(x) = h^{T}H_{f}(x_{0})h$ tienen signo.

## Resumen

* Taylor aproxima localmente mediante una función cuadrática.

* La matriz Hessiana contiene las derivadas de segundo orden.

* En un punto crítico, el signo de $h^{T}H_{f}h$ determina la geometría local.

**Próxima clase:** continuación de clasificación de puntos críticos y método descenso de gradiente.