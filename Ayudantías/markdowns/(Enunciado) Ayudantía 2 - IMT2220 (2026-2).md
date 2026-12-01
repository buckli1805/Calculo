Cálculo para Ciencia de Datos
(IMT2220)

Ayudantía 2

# I. Resumen de Contenido

## Ecuación de la elipse
Podemos describir una elipse (centrada en el origen) con la ecuación
$$
\frac{x^2}{a^2} + \frac{y^2}{b^2} = 1,
$$
para algunos números $a, b \in \mathbb{R}$. De esta manera, la elipse corta al eje $x$ en $x = \pm a$ y corta al eje $y$ en $y = \pm b$.

## Secciones Transversales
Si tenemos una función $f : \mathbb{R}^2 \to \mathbb{R}$, entonces podemos obtener 3 tipos de secciones transversales al cortar la superficie $z = f(x, y)$:
1. Cortando con un plano paralelo al eje $yz$: basta con hacer $x = k$ para diversas constantes $k \in \mathbb{R}$.
2. Cortando con un plano paralelo al eje $xz$: basta con hacer $y = k$.
3. Cortando con un plano paralelo al eje $xy$: basta con hacer $z = k$.
Estas últimas se conocen como **curvas de nivel**.

(Pueden jugar con esta app en [https://www.geogebra.org/m/VWSdjJYT](https://www.geogebra.org/m/VWSdjJYT).)

## Límites en Dos Variables
Cuando tenemos una función $f : \mathbb{R}^2 \to \mathbb{R}$, por ejemplo
$$
f(x,y) = \ln(x^2 + y^2),
$$
podríamos querer conocer su valor cuando $(x, y)$ se acerca a algún punto, por ejemplo,
$$
\lim_{(x,y)\to(1,2)} \ln(x^2 + y^2).
$$
Muchas veces probaremos cuándo es que un límite no existe. Para esto hay que encontrar dos *trayectorias* tales que los límites (acercándonos por esas trayectorias) difieren.
Muchas veces se toman trayectorias como
* $y = mx$, para algún $m \in \mathbb{R}$.
* $y = \text{Polinomio de } x$.
* $y = e^x$.

Cuando queramos saber que un límite existe y, en particular, conocer su valor, podemos intentar apoyarnos de la **continuidad** de la función.

## Continuidad
Sabemos que una función $f : \mathbb{R}^2 \to \mathbb{R}$ es **continua** en un punto $(a, b)$ cuando
$$
\lim_{(x,y)\to(a,b)} f(x, y) = f(a,b).
$$

**Nota**
Pueden pensar que, cuando la función $f$ es continua, entonces el límite puede «entrar» en la función:
$$
\lim_{(x,y)\to(a,b)} f(x, y) = f\left(\lim_{(x,y)\to(a,b)} (x, y)\right) = f(a,b).
$$
Además, sabemos que:
(a) La suma (o resta) de funciones continuas es continua.
(b) El producto de funciones continuas es continuo.
(c) La ponderación por escalar de una función continua es continua
(d) El cociente de funciones continuas es continuo (siempre que el denominador sea distinto de cero).
Con estas herramientas podemos argumentar que otras funciones son continuas.

## Planos
Los planos son conjuntos de puntos de $\mathbb{R}^3$ que satisfacen las ecuaciones del plano. Existen distintas maneras de expresar dichas ecuaciones. Algunas de ellas son:
(a) **Ecuación normal (o vectorial) del plano**: a partir de un vector «normal» al plano, $\mathbf{n}$, y un punto (cualquiera) que está en el plano, $\mathbf{r}_0$, se escribe
$$
\mathbf{n} \cdot (\mathbf{r} - \mathbf{r}_0) = 0,
$$
donde
$$
\mathbf{r} = \begin{pmatrix} x \\ y \\ z \end{pmatrix}
$$
representa a todos los posibles puntos del plano.

**Nota**

Usualmente el vector normal $\mathbf{n}$ se escribe como
$$
\mathbf{n} = \begin{pmatrix} a \\ b \\ c \end{pmatrix},
$$
para $a, b, c \in \mathbb{R}$.

(b) **Ecuación lineal del plano**: al desarrollar el producto punto de la ecuación normal del plano, se obtiene
$$
ax + by + cz + d = 0,
$$
para algún valor $d \in \mathbb{R}$ (y donde $a, b, c \in \mathbb{R}$ corresponden a las entradas del vector normal $\mathbf{n}$).
(c) **Ecuación paramétrica del plano**: si despejamos $z$ de la ecuación lineal del plano (asumiendo $c \neq 0$), es decir,
$$
z = \frac{-ax - by - d}{c}
$$
podemos definir la función vectorial
$$
\mathbf{r}(u, v) = \begin{pmatrix} u \\ v \\ (-au-bu-d)/c \end{pmatrix} \quad \text{para } u, v \in \mathbb{R}.
$$
Al hacer que $u$ y $v$ tomen valores particulares (de $\mathbb{R}$), obtenemos el mismo plano descrito por las ecuaciones anteriores.

# II. Ejercicios

## Problema 1: Secciones Transversales
Use secciones transversales para bosquejar la superficie $z = 4x^2 + y^2$.

## Problema 2: Curvas de Nivel
(a) Elabore un esquema aproximado de un mapa de contorno para la función cuya gráfica se muestra.
(b) Dibuje un mapa de contorno de la función calculando sus curvas de nivel.
1. $f(x, y) = (y – 2x)^2$.
2. $f(x, y) = ye^x$.
3. $h(x,y) = x^2y^2$.

## Problema 3: Límites que no existen
Sea $f: \mathbb{R}^2 \to \mathbb{R}$ definida como
$$
f(x,y) = \begin{cases} \frac{3x^2 y}{x^4+y^2} & \text{si } (x, y) \neq (0,0) \\ 0 & \text{si } (x, y) = (0,0) \end{cases}
$$
(a) Calcule el límite $\lim_{(x,y)\to(0,0)} f (x, y)$ evaluando las trayectorias a través de las rectas $y = mx$ (para cualquier número real $m \neq 0$) y a través de la parábola $y = x^2$.
(b) A partir de los resultados obtenidos en el inciso anterior, explique por qué esta función no es continua en el origen.

## Problema 4: Argumentar Continuidad
Determine el conjunto de puntos en $\mathbb{R}^2$ donde las siguientes funciones son continuas. Justifique su respuesta detalladamente utilizando **exclusivamente** las propiedades de conservación de continuidad vistas en clase (suma, resta, producto, ponderación por un escalar y cociente de funciones continuas):
(a) $h_1 (x, y) = 3x^2y – 5x + 2y^3$
(b) $h_2(x,y) = \frac{x^2-y^2}{x^2+y^2+1}$
(c) $h_3(x,y) = \frac{4xy}{x^2-y^2}$
(d) $h_4(x, y) = \frac{2xy^2}{y^2+4}$

## Problema 5: Planos en $\mathbb{R}^3$
Encuentre una ecuación normal y la ecuación lineal del plano.
(a) El plano que pasa por el origen y es perpendicular al vector
$$
\begin{pmatrix} 1 \\ -2 \\ 5 \end{pmatrix}
$$
(b) El plano que pasa por el punto $(5, 3, 5)$ y tiene vector normal
$$
\begin{pmatrix} 2 \\ 1 \\ -1 \end{pmatrix}
$$
(c) El plano que pasa por el punto $(2, 4, 6)$ y es paralelo al plano $z = x + y$.

## Problema 6: Propuesto
Pruebe que el siguiente límite no existe:
$$
\lim_{(x,y)\to(0,0)} \frac{5y^4 \cos x}{x^4 + y^4}
$$
