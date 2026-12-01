# Clase 20: Teorema de cambio de variables en integrales dobles.

**Cálculo para Ciencia de Datos**
Capítulo 4. Integración en varias variables.
Eduardo Cerpa
Instituto de Ingeniería Matemática y Computacional
Facultad de Matemáticas
Pontificia Universidad Católica de Chile
2do semestre 2026

## En la clase anterior

* **Coordenadas polares:** $x = r\cos\theta$, $y = r\sin\theta$, con:
  

  $$
  dA = r\,dr\,d\theta, \qquad r = \vert \det DT(r,\theta) \vert \text{ (el jacobiano)}.
  $$

* **La integral de Gauss:** $\int_{-\infty}^{\infty} e^{-x^{2}}\,dx = \sqrt{\pi}$.

* **Normal estándar:** $\varphi(z) = \frac{1}{\sqrt{2\pi}}e^{-z^{2}/2}$; $N(\mu, \sigma^{2})$ para alturas, pesos, etc.

## Objetivos de la Clase 20

1. Enunciar el teorema general de cambio de variables y entender el jacobiano como factor de cambio de área.

2. Usar transformaciones para simplificar regiones y calcular integrales.

3. Calcular la densidad de un vector transformado $X = AZ + b$.

## De coordenadas polares al cambio de variables general

### Vimos polares para describir regiones

Hemos usado una transformación de coordenadas polares a cartesianas:

$$
T(r,\theta) = (r\cos\theta, r\sin\theta), \qquad DT(r,\theta) = \begin{pmatrix} \cos\theta & -r\sin\theta \\ \sin\theta & r\cos\theta \end{pmatrix}, \qquad \det DT(r,\theta) = r.
$$

Lleva el rectángulo $D^{*} = [0,R] \times [0,2\pi]$ del plano $(r, \theta)$ al disco $D$ de radio $R$ y centrado en el origen en el plano $(x, y)$. Vimos que:

$$
\iint_{D} f(x,y)\,dA = \int_{0}^{2\pi}\int_{0}^{R} f(r\cos\theta, r\sin\theta)\,r\,dr\,d\theta.
$$

Ahora queremos lo mismo para una transformación cualquiera:

$$
T : D^{*} \subset \mathbb{R}^{2} \rightarrow D \subset \mathbb{R}^{2}, \qquad T(u,v) = (x,y).
$$

> **Pregunta clave:** ¿cuánto cambia el área de un rectángulo pequeño al aplicarle $T$?

### Un rectángulo pequeño se transforma en una región que se aproxima por un paralelogramo

Por la aproximación lineal, con:

$$
T_{u} = \begin{pmatrix} \frac{\partial x}{\partial u}(u_{0},v_{0}) \\ \frac{\partial y}{\partial u}(u_{0},v_{0}) \end{pmatrix}, \qquad T_{v} = \begin{pmatrix} \frac{\partial x}{\partial v}(u_{0},v_{0}) \\ \frac{\partial y}{\partial v}(u_{0},v_{0}) \end{pmatrix},
$$

se tiene:

$$
T(u_{0} + \Delta u, v_{0}) - T(u_{0}, v_{0}) \approx T_{u}\Delta u, \qquad T(u_{0}, v_{0} + \Delta v) - T(u_{0}, v_{0}) \approx T_{v}\Delta v.
$$

La imagen del rectángulo (borde punteado azul) es casi el paralelogramo generado por $T_{u}\Delta u$ y $T_{v}\Delta v$, cuyas columnas forman la matriz $DT(u_{0}, v_{0})$. Su área es:

$$
\text{Área}(T(\text{rectángulo})) \approx \vert \det DT(u_{0},v_{0}) \vert\,\Delta u\,\Delta v.
$$

### Teorema de cambio de variables

**Teorema.** Sean $D^{*}$ y $D$ regiones acotadas del plano, con borde formado por un número finito de curvas suaves, y sea $T : D^{*} \rightarrow D$ tal que:

* $T$ es biyectiva y diferenciable;

* $\det DT(u,v) \neq 0$ para todo $(u, v)$ en el interior de $D^{*}$.

Si $f$ es continua en $D$, entonces:

$$
\iint_{D} f(x,y)\,dx\,dy = \iint_{D^{*}} f(T(u,v))\,\vert \det DT(u,v) \vert\,du\,dv.
$$

* **Idea de la prueba:** la suma de Riemann de la derecha suma $f \times (\text{área del paralelogramo imagen})$ y aproxima la suma de Riemann de la izquierda.

* Las hipótesis pueden fallar en el borde (un conjunto de área cero). En polares, $\det DT = r = 0$ en $r = 0$ y $T$ no es inyectiva en $\theta = 0, 2\pi$. Esto no importa porque nos interesan regiones con área y la propiedad falla en un punto.

* Para densidades ($f \ge 0$) el resultado vale también en todo $\mathbb{R}^{2}$, tomando límites de regiones acotadas.

* **Notación:** $\det DT = \dfrac{\partial(x,y)}{\partial(u,v)}$.

## Transformaciones lineales y jacobiano inverso

### Transformaciones lineales: $\vert \det A \vert$ es el factor de área

Si $T(u) = Au + b$ con $A$ una matriz $2 \times 2$ constante, entonces $DT = A$ y:

$$
\text{Área}(T(D^{*})) = \vert \det A \vert\,\text{Área}(D^{*})
$$

(exacto, no sólo aproximado).

| Transformación | $A$ | $\det A$ | 
| :--- | :---: | :---: | 
| Escalar los ejes (cambiar unidades) | $\begin{pmatrix} a & 0 \\ 0 & b \end{pmatrix}$ | $ab$ | 
| Rotar en un ángulo $\alpha$ | $\begin{pmatrix} \cos\alpha & -\sin\alpha \\ \sin\alpha & \cos\alpha \end{pmatrix}$ | $1$ | 
| Proyectar sobre una recta | $\begin{pmatrix} 1 & 0 \\ 0 & 0 \end{pmatrix}$ | $0$ | 

**Ejemplo:** pasar la altura de cm a m y el peso de kg a g multiplica las áreas por $0.01 \cdot 1000 = 10$.

> Si $\det A = 0$, $T$ aplasta el plano sobre una recta: no es invertible y el teorema no se aplica.

### Jacobiano de la transformación inversa

Muchas veces conocemos las nuevas variables como funciones de las antiguas, $(u,v) = S(x,y)$, y no queremos despejar $(x,y) = T(u,v)$.

Como $S(T(u,v)) = (u,v)$, la regla de la cadena da:

$$
DS(T(u, v))\,DT(u, v) = I.
$$

Es decir, $\det DS \cdot \det DT = 1$:

$$
\frac{\partial(x,y)}{\partial(u,v)} = \frac{1}{\frac{\partial(u,v)}{\partial(x,y)}}
$$

(evaluados en puntos correspondientes).

* **Lectura:** si $T$ multiplica las áreas por $3$, la inversa las divide por $3$.

* **Requisito:** $\dfrac{\partial(u,v)}{\partial(x,y)} \neq 0$.

## Ejemplos y ejercicios de cambio de variables

### Ejemplo: una región con bordes inclinados

*(La diapositiva 10 muestra el cuadrado inclinado* $D$ *limitado por las rectas* $x - y = 0$*,* $x + y = 0$*,* $x + y = 2$ *y* $x - y = 2$*).*

Calcule:

$$
I = \iint_{D} (x^{2} - y^{2})\,dA,
$$

donde $D$ es el cuadrado inclinado de la figura.

Con Fubini habría que partir $D$ en dos triángulos. Las fronteras sugieren:

$$
u = x + y, \qquad v = x - y, \qquad D^{*} = [0,2] \times [0,2].
$$

Sin despejar:

$$
\frac{\partial(u,v)}{\partial(x,y)} = \begin{vmatrix} 1 & 1 \\ 1 & -1 \end{vmatrix} = -2, \qquad \text{luego } \left\vert \frac{\partial(x,y)}{\partial(u,v)} \right\vert = \frac{1}{2},
$$

es decir, $dx\,dy = \frac{1}{2}\,du\,dv$. *(Verificación:* $x = \frac{u+v}{2}$, $y = \frac{u-v}{2}$ y $\begin{vmatrix} 1/2 & 1/2 \\ 1/2 & -1/2 \end{vmatrix} = -\frac{1}{2}$*).*

Además el integrando se simplifica: $x^{2} - y^{2} = (x + y)(x - y) = uv$. Entonces:

$$
I = \int_{0}^{2}\int_{0}^{2} uv \cdot \frac{1}{2}\,du\,dv = \frac{1}{2} \cdot 2 \cdot 2 = 2.
$$

**Control:** $\text{Área}(D) = \int_{0}^{2}\int_{0}^{2} \frac{1}{2}\,du\,dv = 2$, el área de un cuadrado de lado $\sqrt{2}$.

### Ejercicio 1

Considere en el primer cuadrante del plano cartesiano $XY$ una región $R$ acotada por las curvas:

$$
xy = 1, \qquad xy = 2, \qquad y = x/2, \qquad y = 3x.
$$

Calcule la integral sobre $R$ de la función $g(x,y) = x^{2}y^{2}y$ *(nota: en la diapositiva figura escrito como* $x^{2}y^{2}y$*, es decir,* $x^{2}y^{3}$*)*.

**Respuesta:** Hacemos el cambio de variable $u = xy$ y $v = y/x$ y aplicamos el Teorema de cambio de variable para llegar al valor:

$$
\iint_{R} g(x,y)\,dA = \frac{7}{6}\ln(6).
$$

### Ejercicio 2

Sea $D$ la región limitada por las rectas $x - 2y = 0$, $x - 2y = 4$, $x + y = 1$ y $x + y = 4$. Calcule $\iint_{D} (x + y)\,dA$ usando $u = x - 2y$, $v = x + y$ (sin despejar $x, y$).

**Respuesta:**

$$
\frac{\partial(u,v)}{\partial(x,y)} = \begin{vmatrix} 1 & -2 \\ 1 & 1 \end{vmatrix} = 3, \qquad dA = \frac{1}{3}\,du\,dv \quad \text{y} \quad D^{*} = [0,4] \times [1,4];
$$

$$
\int_{0}^{4}\int_{1}^{4} \frac{v}{3}\,dv\,du = \frac{1}{3} \cdot 4 \cdot \frac{15}{2} = 10.
$$

### Ejercicio 3

Considere en el primer cuadrante del plano cartesiano $XY$ una región $D$ acotada por las curvas:

$$
x^{2} + y^{2} = 4, \qquad x^{2} + y^{2} = 9, \qquad y = 2x, \qquad y = 2x - 4.
$$

(a) Dibuje la región $D$.

(b) Calcule la integral sobre $D$ de la función $\rho(x,y) = 4x + 8y$.

**Respuesta:** Hacemos el cambio de variable $u = x^{2} + y^{2}$, $v = y - 2x$. Luego:

$$
\frac{\partial(u,v)}{\partial(x,y)} = 2x + 4y.
$$

Así queda luego del cambio de variable:

$$
\iint_{D} \rho(x,y)\,dA = \int_{4}^{9}\int_{-4}^{0} 2\,dv\,du = 40.
$$

## Transformación de densidades

### ¿Qué le pasa a una densidad al transformar los datos?

Sea $Z$ un vector aleatorio en $\mathbb{R}^{2}$ con densidad $p_{Z}$, y sea:

$$
X = T(Z) = AZ + b, \qquad A \text{ invertible}.
$$

Para cualquier región $D$:

$$
\mathbb{P}(X \in D) = \mathbb{P}(Z \in T^{-1}(D)) = \iint_{T^{-1}(D)} p_{Z}(z)\,dz.
$$

Cambiamos variables con $z = T^{-1}(x) = A^{-1}(x - b)$, que lleva $D$ en $T^{-1}(D)$ y tiene jacobiano constante $\det A^{-1} = \dfrac{1}{\det A}$:

$$
\mathbb{P}(X \in D) = \iint_{D} p_{Z}(A^{-1}(x - b))\frac{1}{\vert \det A \vert}\,dx.
$$

Como esto vale para toda región $D$, el integrando es la densidad de $X$.

### Densidad de $AZ + b$

**Teorema.** Si $Z$ tiene densidad $p_{Z}$ y $X = AZ + b$ con $A$ invertible, entonces:

$$
p_{X}(x) = \frac{1}{\vert \det A \vert}p_{Z}(A^{-1}(x - b)).
$$

**Lectura:**

* $A^{-1}(x - b)$: "deshacer" la transformación para saber de qué punto $z$ viene $x$.

* $\dfrac{1}{\vert \det A \vert}$: la probabilidad no cambia, pero se reparte en un área $\vert \det A \vert$ veces mayor; la densidad es probabilidad por unidad de área, así que se divide por $\vert \det A \vert$.

**Control:** $p_{X} \ge 0$ y, por el mismo cambio de variables, $\iint_{\mathbb{R}^{2}} p_{X}(x)\,dx = \iint_{\mathbb{R}^{2}} p_{Z}(z)\,dz = 1$.

### Caso 1: estandarizar es un cambio de variables

Cuando estandarizamos datos: $z = \dfrac{x - \mu}{\sigma}$. Al revés, $x = \sigma z + \mu$.

* **En una variable:** si $Z$ tiene densidad $\varphi$ y $X = \sigma Z + \mu$ ($\sigma > 0$), la fórmula (versión 1D) da:
  

  $$
  p_{X}(x) = \frac{1}{\sigma}\varphi\left(\frac{x - \mu}{\sigma}\right) = \frac{1}{\sigma\sqrt{2\pi}}e^{-(x - \mu)^{2}/(2\sigma^{2})},
  $$
  
  que es exactamente la densidad $N(\mu, \sigma^{2})$ de la clase anterior.

* **En dos variables:** $A = \begin{pmatrix} \sigma_{1} & 0 \\ 0 & \sigma_{2} \end{pmatrix}$, $\det A = \sigma_{1}\sigma_{2}$, y:
  

  $$
  p_{X}(x,y) = \frac{1}{\sigma_{1}\sigma_{2}}p_{Z}\left(\frac{x - \mu_{1}}{\sigma_{1}}, \frac{y - \mu_{2}}{\sigma_{2}}\right).
  $$

Con los datos, $\sigma_{1} \approx 9.27$ cm y $\sigma_{2} \approx 9.61$ kg: la densidad en $(\text{cm}, \text{kg})$ es la densidad estandarizada dividida por $\sigma_{1}\sigma_{2} \approx 89.1\text{ cm}\cdot\text{kg}$.

> **Ojo:** un cambio diagonal sólo estira los ejes; no puede inclinar la nube.

### Caso 2: rotar

Sea $U$ una matriz de rotación, es decir, esta matriz cumple $U^{T}U = I$ y $\det U = 1$. Definamos $X = UZ$. Entonces $U^{-1} = U^{T}$ y:

$$
p_{X}(x) = p_{Z}(U^{T}x).
$$

La densidad sólo se rota: el mismo "cerro", girado. No hay que corregir alturas porque las rotaciones no cambian áreas.

**Ejemplo:** si $Z$ es normal estándar,

$$
p_{X}(x) = \frac{1}{2\pi}e^{-\|U^{T}x\|^{2}/2} = \frac{1}{2\pi}e^{-\|x\|^{2}/2} = p_{Z}(x),
$$

porque las rotaciones preservan la norma.

> La normal estándar es invariante por rotaciones. Rotar un círculo no lo inclina. Para obtener una elipse inclinada hay que estirar primero y rotar después.

## Resumen

* **Cambio de variables:** si $T : D^{*} \rightarrow D$ es biyectiva, $C^{1}$ y $\det DT \neq 0$,
  

  $$
  \iint_{D} f\,dx\,dy = \iint_{D^{*}} f(T(u,v))\,\vert \det DT \vert\,du\,dv.
  $$

* $\vert \det DT \vert$ es el factor local de cambio de área; polares es el caso $\vert \det DT \vert = r$.

* Para $T$ lineal, $\vert \det A \vert$ es el factor (exacto) de área; el jacobiano de la inversa es el inverso del jacobiano.

* **Densidad transformada:** $X = AZ + b \implies p_{X}(x) = \dfrac{1}{\vert \det A \vert}p_{Z}(A^{-1}(x - b))$.

* **Próximas clases:** integrales triples, coordenadas cilíndricas y esféricas.