# Clase 22: Coordenadas esféricas. Probabilidades en $\mathbb{R}^{3}$ y en dimensión alta

**Cálculo para Ciencia de Datos**
Capítulo 4. Integración en varias variables.
Eduardo Cerpa
Instituto de Ingeniería Matemática y Computacional
Facultad de Matemáticas
Pontificia Universidad Católica de Chile
2do semestre 2026

## En la clase anterior

* **Integral triple:** límite de sumas de Riemann sobre cajas; Fubini en cualquiera de los $6$ órdenes.

* **Regiones elementales** respecto a $xy$, $yz$, $xz$, por ejemplo:

  $$
  \iiint_{T} f\,dV = \iint_{R}\int_{k_{1}(x,y)}^{k_{2}(x,y)} f(x,y,z)\,dz\,dA.
  $$

* **Teorema de cambio de variables:**

  $$
  \iiint_{D} f\,dx\,dy\,dz = \iiint_{D^{*}} f(F(u,v,w))\left\vert \frac{\partial(x,y,z)}{\partial(u,v,w)} \right\vert du\,dv\,dw.
  $$

* **Cilíndricas:** $x = r\cos\theta$, $y = r\sin\theta$, $z = z$, $dV = r\,dr\,d\theta\,dz$.

## Objetivos de la Clase 22

1. Usar coordenadas esféricas cuando el sólido tiene simetría alrededor de un punto, y variantes adaptadas a elipsoides.

2. Calcular volúmenes e integrales sobre bolas, conos y sus intersecciones.

3. Aplicar las integrales triples a probabilidades en $\mathbb{R}^{3}$: densidad uniforme y normal estándar.

4. Extender las ideas a $\mathbb{R}^{n}$ y explicar la maldición de la dimensionalidad.

## Coordenadas esféricas

### Definición

$$
x = \rho\sin\varphi\cos\theta, \qquad y = \rho\sin\varphi\sin\theta, \qquad z = \rho\cos\varphi,
$$

con $\rho \ge 0$, $0 \le \varphi \le \pi$, $0 \le \theta < 2\pi$.

* $\rho = \sqrt{x^{2} + y^{2} + z^{2}}$: distancia al origen;

* $\varphi$: ángulo medido desde el eje $z$ positivo;

* $\theta$: el mismo ángulo de las polares/cilíndricas.

Notar que $r = \rho\sin\varphi$ es la distancia al eje $z$.

* $\rho = \text{cte}$: esfera; $\varphi = \text{cte}$: cono; $\theta = \text{cte}$: semiplano.

Se usan cuando el problema tiene simetría alrededor de un punto: bolas, cáscaras, densidades que dependen sólo de la distancia al centro.

### De cilíndricas a esféricas

Un punto del espacio queda determinado por las tres coordenadas $(\rho, \varphi, \theta)$. Partimos de las cilíndricas:

$$
x = r\cos\theta, \qquad y = r\sin\theta,
$$

y escribimos la altura $z$ y la distancia al eje $r$ usando el triángulo rectángulo de hipotenusa $\rho$ y ángulo $\varphi$ en el origen:

$$
z = \rho\cos\varphi, \qquad r = \rho\sin\varphi.
$$

Se sigue:

$$
x = \rho\sin\varphi\cos\theta, \qquad y = \rho\sin\varphi\sin\theta, \qquad z = \rho\cos\varphi,
$$

con $\rho \ge 0$, $0 \le \varphi \le \pi$, $0 \le \theta < 2\pi$, y además:

$$
\rho^{2} = x^{2} + y^{2} + z^{2}, \qquad \tan\varphi = \frac{\sqrt{x^{2} + y^{2}}}{z} \quad (z \neq 0).
$$

Como veremos, el jacobiano de esta transformación es $\rho^{2}\sin\varphi$.

### El elemento de volumen: argumento geométrico

Al variar $\rho, \varphi, \theta$ un poco, se forma una "caja esférica" casi rectangular, con lados:

* en la dirección radial: $d\rho$;

* a lo largo de un meridiano (círculo de radio $\rho$): $\rho\,d\varphi$;

* a lo largo de un paralelo (círculo de radio $r = \rho\sin\varphi$): $\rho\sin\varphi\,d\theta$.

Multiplicando:

$$
dV = \rho^{2}\sin\varphi\,d\rho\,d\varphi\,d\theta.
$$

> Cerca de los polos ($\varphi \approx 0$ o $\pi$) los paralelos son pequeños y las celdas se achican: por eso aparece $\sin\varphi$. El factor $\rho^{2}$ dice que las celdas lejanas son más grandes.

### El elemento de volumen: con la Jacobiana

Para $T(\rho, \varphi, \theta) = (\rho\sin\varphi\cos\theta, \rho\sin\varphi\sin\theta, \rho\cos\varphi)$:

$$
DT = \begin{pmatrix} \sin\varphi\cos\theta & \rho\cos\varphi\cos\theta & -\rho\sin\varphi\sin\theta \\ \sin\varphi\sin\theta & \rho\cos\varphi\sin\theta & \rho\sin\varphi\cos\theta \\ \cos\varphi & -\rho\sin\varphi & 0 \end{pmatrix}.
$$

Desarrollando por la tercera fila:

$$
\begin{aligned} \det DT &= \cos\varphi\left(\rho^{2}\sin\varphi\cos\varphi\cos^{2}\theta + \rho^{2}\sin\varphi\cos\varphi\sin^{2}\theta\right) \\ &\quad + \rho\sin\varphi\left(\rho\sin^{2}\varphi\cos^{2}\theta + \rho\sin^{2}\varphi\sin^{2}\theta\right) \\ &= \rho^{2}\sin\varphi\cos^{2}\varphi + \rho^{2}\sin^{3}\varphi = \rho^{2}\sin\varphi. \end{aligned}
$$

Como $0 \le \varphi \le \pi$, $\sin\varphi \ge 0$ y $\vert \det DT \vert = \rho^{2}\sin\varphi$. Luego:

$$
\iiint_{E} f\,dV = \iiint_{E^{*}} f(\rho\sin\varphi\cos\theta, \rho\sin\varphi\sin\theta, \rho\cos\varphi)\,\rho^{2}\sin\varphi\,d\rho\,d\varphi\,d\theta.
$$

### Superficies en coordenadas esféricas

* **Ejemplo 1.** La esfera $x^{2} + y^{2} + (z - 1)^{2} = 1$, de centro $(0, 0, 1)$ y radio $1$:

  $$
  x^{2} + y^{2} + z^{2} = 2z \iff \rho^{2} = 2\rho\cos\varphi \iff \rho = 2\cos\varphi, \qquad 0 \le \varphi \le \frac{\pi}{2}.
  $$

* **Ejemplo 2.** El cono $z = \sqrt{x^{2} + y^{2}}$:

  $$
  \rho\cos\varphi = \rho\sin\varphi \iff \tan\varphi = 1 \iff \varphi = \frac{\pi}{4}.
  $$

* **Ejemplo 3.** El plano $z = 1$:

  $$
  \rho\cos\varphi = 1 \iff \rho = \frac{1}{\cos\varphi}, \qquad 0 \le \varphi < \frac{\pi}{2}.
  $$

> **Regla:** $\rho = \text{cte}$ son esferas centradas en el origen, $\varphi = \text{cte}$ son conos con vértice en el origen y $\theta = \text{cte}$ son semiplanos que contienen al eje $z$.

### Ejemplos de integración en coordenadas esféricas

#### Ejemplo 4: volumen de la bola

La bola $B_{R} = \{x^{2} + y^{2} + z^{2} \le R^{2}\}$ es, en esféricas, la caja $0 \le \rho \le R$, $0 \le \varphi \le \pi$, $0 \le \theta \le 2\pi$.

Por el Teorema de cambio de variables y Fubini, la integral se separa en tres integrales simples:

$$
\text{Vol}(B_{R}) = \iiint_{B_{R}} dV = \int_{0}^{2\pi} d\theta \int_{0}^{\pi} \sin\varphi\,d\varphi \int_{0}^{R} \rho^{2}\,d\rho = 2\pi \cdot 2 \cdot \frac{R^{3}}{3} = \frac{4}{3}\pi R^{3}.
$$

En cartesianas habría que calcular $\int_{-R}^{R}\int_{-\sqrt{R^{2}-x^{2}}}^{\sqrt{R^{2}-x^{2}}} 2\sqrt{R^{2}-x^{2}-y^{2}}\,dy\,dx$, lo que es bastante más largo.

#### Ejemplo 5: un cono con tapa esférica

Calcular $\iiint_{D} z\,dV$, donde $D$ es la región acotada por el cono $z = \sqrt{x^{2} + y^{2}}$ y la esfera $x^{2} + y^{2} + z^{2} = z$.

En esféricas:

* la esfera: $\rho^{2} = \rho\cos\varphi$, es decir $\rho = \cos\varphi$;

* el cono: $\varphi = \frac{\pi}{4}$.

Luego $D$: $0 \le \theta \le 2\pi$, $0 \le \varphi \le \frac{\pi}{4}$, $0 \le \rho \le \cos\varphi$.

$$
\begin{aligned} \iiint_{D} z\,dV &= \int_{0}^{2\pi}\int_{0}^{\pi/4}\int_{0}^{\cos\varphi} (\rho\cos\varphi)\,\rho^{2}\sin\varphi\,d\rho\,d\varphi\,d\theta \\ &= 2\pi\int_{0}^{\pi/4} \frac{\cos^{5}\varphi\sin\varphi}{4}\,d\varphi = \frac{\pi}{2}\left[-\frac{\cos^{6}\varphi}{6}\right]_{0}^{\pi/4} = \frac{\pi}{12}\left(1 - \frac{1}{8}\right) = \frac{7\pi}{96}. \end{aligned}
$$

### Esféricas adaptadas a un elipsoide

Para el elipsoide $\frac{x^{2}}{a^{2}} + \frac{y^{2}}{b^{2}} + \frac{z^{2}}{c^{2}} \le 1$ conviene modificar las esféricas:

$$
x = a\rho\sin\varphi\cos\theta, \qquad y = b\rho\sin\varphi\sin\theta, \qquad z = c\rho\cos\varphi.
$$

Es la composición del cambio lineal $x = au$, $y = bv$, $z = cw$ (jacobiano $abc$) con las esféricas en $(u, v, w)$ (jacobiano $\rho^{2}\sin\varphi$). Por la regla de la cadena, los jacobianos se multiplican:

$$
\frac{\partial(x,y,z)}{\partial(\rho,\varphi,\theta)} = abc\,\rho^{2}\sin\varphi.
$$

En estas variables el elipsoide es simplemente $\rho \le 1$, luego:

$$
\text{Vol} = \int_{0}^{2\pi}\int_{0}^{\pi}\int_{0}^{1} abc\,\rho^{2}\sin\varphi\,d\rho\,d\varphi\,d\theta = \frac{4}{3}\pi abc.
$$

## Probabilidades en tres dimensiones

### Densidades en tres variables

Todo lo que hicimos en el plano funciona en $\mathbb{R}^{3}$. Una función $p : \mathbb{R}^{3} \rightarrow \mathbb{R}$ es una densidad de probabilidad del vector aleatorio $(X, Y, Z)$ si:

$$
p(x,y,z) \ge 0, \qquad \iiint_{\mathbb{R}^{3}} p(x,y,z)\,dV = 1, \qquad \mathbb{P}((X,Y,Z) \in E) = \iiint_{E} p\,dV.
$$

**Independencia.** Diremos que $X, Y, Z$ son independientes si la densidad conjunta es el producto de las densidades de cada variable:

$$
p(x,y,z) = p_{X}(x)p_{Y}(y)p_{Z}(z).
$$

Intuitivamente: saber el valor de una de ellas no cambia lo que esperamos de las otras. En ese caso, para una caja:

$$
\mathbb{P}(X \in I, Y \in J, Z \in K) = \mathbb{P}(X \in I)\mathbb{P}(Y \in J)\mathbb{P}(Z \in K)
$$

(es Fubini: la integral de un producto sobre una caja se separa).

### Ejemplos de probabilidades en $\mathbb{R}^{3}$

#### Ejemplo: tres micros

Tres líneas de micro pasan cada $10$ minutos, sin coordinarse. Llegamos al paradero sin mirar el reloj; $T_{1}, T_{2}, T_{3}$ son los tiempos de espera de cada línea.

Son independientes y uniformes en $[0, 10]$, así que la densidad conjunta es el producto:

$$
p(t_{1}, t_{2}, t_{3}) = \frac{1}{10} \cdot \frac{1}{10} \cdot \frac{1}{10} = \frac{1}{1000} \quad \text{en } [0, 10]^{3}.
$$

Probabilidad de que las tres pasen en menos de $5$ minutos:

$$
\mathbb{P}(T_{1} \le 5, T_{2} \le 5, T_{3} \le 5) = \int_{0}^{5}\int_{0}^{5}\int_{0}^{5} \frac{1}{1000}\,dt_{3}\,dt_{2}\,dt_{1} = \frac{125}{1000} = \frac{1}{8}.
$$

#### Ejemplo: ¿cuánto esperamos en total?

Con las tres micros, ¿cuál es la probabilidad de que la suma de las esperas sea a lo más $10$ minutos?

Es la región $E = \{t_{1}, t_{2}, t_{3} \ge 0, \; t_{1} + t_{2} + t_{3} \le 10\}$.

Proyección: el triángulo $D = \{t_{1}, t_{2} \ge 0, \; t_{1} + t_{2} \le 10\}$, y sobre cada punto de $D$, $0 \le t_{3} \le 10 - t_{1} - t_{2}$.

$$
\begin{aligned} \mathbb{P}(T_{1} + T_{2} + T_{3} \le 10) &= \int_{0}^{10}\int_{0}^{10-t_{1}}\int_{0}^{10-t_{1}-t_{2}} \frac{1}{1000}\,dt_{3}\,dt_{2}\,dt_{1} \\ &= \frac{1}{1000}\int_{0}^{10} \frac{(10 - t_{1})^{2}}{2}\,dt_{1} = \frac{1}{1000} \cdot \frac{1000}{6} = \frac{1}{6} \approx 0.167. \end{aligned}
$$

> Densidad uniforme: probabilidad $=$ fracción de volumen; el tetraedro ocupa $\frac{1}{6}$ del cubo.

### Un punto al azar en una bola

Sea $(X, Y, Z)$ uniforme en la bola $B_{R}$, es decir su densidad de probabilidad es constante $p(x,y,z) = C$ en $B_{R}$. Por el Ejemplo 4, la normalización da:

$$
1 = C \cdot \frac{4}{3}\pi R^{3} \implies C = \frac{3}{4\pi R^{3}}.
$$

Probabilidad de estar a distancia a lo más $r$ del centro ($0 \le r \le R$):

$$
\mathbb{P}(\rho \le r) = \frac{\text{Vol}(B_{r})}{\text{Vol}(B_{R})} = \frac{\frac{4}{3}\pi r^{3}}{\frac{4}{3}\pi R^{3}} = \left(\frac{r}{R}\right)^{3}.
$$

El exponente $3$ es la dimensión: en el intervalo $[-R, R]$ sería $\frac{r}{R}$ y en el disco, $\left(\frac{r}{R}\right)^{2}$.

#### ¿Dónde está el volumen de una bola?

Con $r = 0.9R$: $\mathbb{P}(\rho \le 0.9R) = 0.9^{3} = 0.729$. Es decir:

* sólo el $72.9\%$ de los puntos está en el interior $\rho \le 0.9R$;

* el $27.1\%$ está en la cáscara de grosor $10\%$ del radio.

Y la mitad interior en radio, $\rho \le R/2$, tiene sólo $\left(\frac{1}{2}\right)^{3} = 12.5\%$.

| Región | 1D: $[-R, R]$ | 2D: disco | 3D: bola | 
| ----- | ----- | ----- | ----- | 
| fracción en $\rho \le 0.9R$ | $0.9$ | $0.81$ | $0.729$ | 
| fracción en la cáscara $0.9R < \rho \le R$ | $0.1$ | $0.19$ | $0.271$ | 

> A medida que sube la dimensión, la cáscara se lleva una parte cada vez mayor del volumen.

### La normal estándar en tres dimensiones

Sean $Z_{1}, Z_{2}, Z_{3}$ independientes, cada una normal estándar con densidad $\phi(t) = \frac{1}{\sqrt{2\pi}}e^{-t^{2}/2}$. Por independencia, la densidad de $(Z_{1}, Z_{2}, Z_{3})$ es el producto:

$$
p(x,y,z) = \phi(x)\phi(y)\phi(z) = \frac{1}{(2\pi)^{3/2}}e^{-(x^{2} + y^{2} + z^{2})/2} = \frac{1}{(2\pi)^{3/2}}e^{-\rho^{2}/2}.
$$

* Sólo depende de $\rho$: simetría esférica, las superficies de nivel son esferas.

* Es máxima en el origen.

* Es el modelo de tres variables estandarizadas e independientes (por ejemplo, tres mediciones con errores independientes).

¿Integra $1$? Con Fubini en cartesianas: $\left(\int_{-\infty}^{\infty} \phi\right)^{3} = 1^{3} = 1$. Hagámoslo también en esféricas: nos dará la distribución de la distancia al origen.

#### Normalización en esféricas

$$
\iiint_{\mathbb{R}^{3}} e^{-\rho^{2}/2}\,dV = \int_{0}^{2\pi} d\theta \int_{0}^{\pi} \sin\varphi\,d\varphi \int_{0}^{\infty} \rho^{2}e^{-\rho^{2}/2}\,d\rho = 4\pi \int_{0}^{\infty} \rho^{2}e^{-\rho^{2}/2}\,d\rho.
$$

Integral radial, por partes con $u = \rho$, $dv = \rho e^{-\rho^{2}/2}\,d\rho$, $v = -e^{-\rho^{2}/2}$:

$$
\int_{0}^{\infty} \rho^{2}e^{-\rho^{2}/2}\,d\rho = \left[-\rho e^{-\rho^{2}/2}\right]_{0}^{\infty} + \int_{0}^{\infty} e^{-\rho^{2}/2}\,d\rho = 0 + \int_{0}^{\infty} e^{-\rho^{2}/2}\,d\rho.
$$

Con $\rho = \sqrt{2}s$ y $\int_{-\infty}^{\infty} e^{-s^{2}}\,ds = \sqrt{\pi}$:

$$
\int_{0}^{\infty} e^{-\rho^{2}/2}\,d\rho = \sqrt{2}\int_{0}^{\infty} e^{-s^{2}}\,ds = \sqrt{2} \cdot \frac{\sqrt{\pi}}{2} = \sqrt{\frac{\pi}{2}}.
$$

Entonces:

$$
\int_{0}^{\infty} \rho^{2}e^{-\rho^{2}/2}\,d\rho = \sqrt{\frac{\pi}{2}} \approx 1.2533, \qquad 4\pi\sqrt{\frac{\pi}{2}} = 2\sqrt{2}\pi^{3/2} = (2\pi)^{3/2}.
$$

Luego $\iiint_{\mathbb{R}^{3}} p\,dV = 1$. Las dos cuentas coinciden.

#### ¿A qué distancia del origen caen los puntos?

Sea $D = \sqrt{Z_{1}^{2} + Z_{2}^{2} + Z_{3}^{2}}$. Integrando primero los ángulos ($4\pi$):

$$
\mathbb{P}(a \le D \le b) = \int_{a}^{b} \underbrace{4\pi\rho^{2}}_{\text{área de la esfera}} \cdot \underbrace{\frac{1}{(2\pi)^{3/2}}e^{-\rho^{2}/2}}_{\text{densidad en la esfera}}\,d\rho = \int_{a}^{b} \underbrace{\sqrt{\frac{2}{\pi}}\rho^{2}e^{-\rho^{2}/2}}_{f_{D}(\rho)}\,d\rho.
$$

Derivando:

$$
f_{D}^{\prime}(\rho) \propto (2\rho - \rho^{3})e^{-\rho^{2}/2} = 0 \implies \text{máximo en } \rho = \sqrt{2} \approx 1.41, \text{ no en } 0.
$$

La densidad $p$ es máxima en el centro, pero hay muy poco volumen cerca del centro ($4\pi\rho^{2} \rightarrow 0$).

> Densidad alta $\neq$ muchos puntos: $\text{probabilidad} = \text{densidad} \times \text{volumen}$.

#### Comparación en 1, 2 y 3 dimensiones

Probabilidad de que una normal estándar caiga a distancia $\le a$ del origen:

| $a$ | 1D: $\mathbb{P}(\vert Z \vert \le a)$ | 2D: $\mathbb{P}(\Vert Z \Vert \le a) = 1 - e^{-a^{2}/2}$ | 3D: $\mathbb{P}(D \le a)$ | 
| ----- | ----- | ----- | ----- | 
| $a = 1$ | $0.683$ | $0.393$ | $0.199$ | 
| $a = 2$ | $0.954$ | $0.865$ | $0.739$ | 
| $a = 3$ | $0.997$ | $0.989$ | $0.971$ | 

En 3D, integrando por partes igual que antes:

$$
\mathbb{P}(D \le a) = \sqrt{\frac{2}{\pi}}\int_{0}^{a} \rho^{2}e^{-\rho^{2}/2}\,d\rho = \mathbb{P}(\vert Z \vert \le a) - \sqrt{\frac{2}{\pi}}a\,e^{-a^{2}/2},
$$

por ejemplo $\mathbb{P}(D \le 1) = 0.6827 - 0.4839 = 0.1987$.

> En 3D, sólo $1$ de cada $5$ puntos está en la bola de radio $1$, aunque ahí la densidad es la más alta. Al aumentar la dimensión, la probabilidad se aleja del centro.

## Dimensión alta y la maldición de la dimensionalidad

### Los datos reales tienen más de dos variables

En la ficha de un estudiante no hay sólo altura y peso:

| Estudiante | Altura (cm) | Peso (kg) | Edad (años) | $\dots$ | Variable $n$ | 
| ----- | ----- | ----- | ----- | ----- | ----- | 
| $1$ | $162.9$ | $61.7$ | $x_{13}$ | $\dots$ | $x_{1n}$ | 
| $\vdots$ | $\vdots$ | $\vdots$ | $\vdots$ | $\ddots$ | $\vdots$ | 

Cada estudiante es un punto de $\mathbb{R}^{n}$, y un modelo es una densidad $p(x_{1}, \dots, x_{n})$.

### La maldición de la dimensionalidad

Volvamos al ejemplo del inicio del curso: lanzamos $1000$ puntos al azar en $[0,1]^{n}$ y miramos las distancias.

| Dimensión $n$ | Distancia mínima | Distancia máxima | 
| ----- | ----- | ----- | 
| $2$ | $0.05$ | $1.20$ | 
| $10$ | $0.70$ | $1.80$ | 
| $100$ | $3.70$ | $4.30$ | 
| $1000$ | $12.7$ | $13.1$ | 

En dimensión alta todas las distancias se parecen: el "vecino más cercano" de $k$-NN está casi tan lejos como el más lejano.

**¿Por qué ocurre esto?** La respuesta está en cómo se reparten el volumen y la probabilidad en dimensión alta. Para entenderlo hay que integrar en 3D y luego en $n$ dimensiones.

### Bolas en $\mathbb{R}^{n}$: todo el volumen está en la cáscara

Definiendo la integral en $\mathbb{R}^{n}$ con cajas $n$-dimensionales (igual que en 2D y 3D), se obtiene (lo enunciamos sin demostración):

$$
\text{Vol}\left(B_{R}^{(n)}\right) = V_{n}R^{n}, \qquad V_{1} = 2, \; V_{2} = \pi, \; V_{3} = \frac{4}{3}\pi, \; V_{4} = \frac{\pi^{2}}{2}.
$$

Lo que importa es el $R^{n}$: al escalar por $t$, el volumen se multiplica por $t^{n}$. Así, para un punto uniforme en la bola:

$$
\mathbb{P}(\text{cáscara de grosor } \varepsilon R) = 1 - (1 - \varepsilon)^{n} \xrightarrow[n \rightarrow \infty]{} 1.
$$

| $\varepsilon$ \ $n$ | $1$ | $2$ | $3$ | $10$ | $20$ | $100$ | 
| ----- | ----- | ----- | ----- | ----- | ----- | ----- | 
| $\varepsilon = 0.1$ | $0.100$ | $0.190$ | $0.271$ | $0.651$ | $0.878$ | $0.99997$ | 
| $\varepsilon = 0.01$ | $0.010$ | $0.020$ | $0.030$ | $0.096$ | $0.182$ | $0.634$ | 

> En $\mathbb{R}^{100}$, el $99.997\%$ del volumen de la bola está en la cáscara de grosor $10\%$: la bola está "hueca".

### El cubo y su bola inscrita

¿Qué fracción del cubo $[-1,1]^{n}$ ocupa la bola de radio $1$?

$$
\frac{\text{Vol}\left(B_{1}^{(n)}\right)}{\text{Vol}([-1,1]^{n})} = \frac{V_{n}}{2^{n}}.
$$

* $n = 2$: $\frac{\pi}{4} \approx 0.785$.

* $n = 3$: $\frac{4\pi/3}{8} = \frac{\pi}{6} \approx 0.524$.

| $n$ | $1$ | $2$ | $3$ | $5$ | $10$ | $20$ | 
| ----- | ----- | ----- | ----- | ----- | ----- | ----- | 
| $V_{n}/2^{n}$ | $1$ | $0.785$ | $0.524$ | $0.164$ | $0.0025$ | $2.5 \times 10^{-8}$ | 

> Si los datos son uniformes en $[-1,1]^{20}$, sólo $2$ de cada $100$ millones están a distancia $\le 1$ del centro: casi todo el cubo está en las esquinas. La esquina $(1, \dots, 1)$ está a distancia $\sqrt{n}$ del centro.

## Síntesis del Capítulo 4

### Elegir coordenadas según la simetría

| Simetría | Coordenadas | Elemento | Ejemplo | 
| ----- | ----- | ----- | ----- | 
| rectangular | $(x, y)$, $(x, y, z)$ | $dx\,dy$, $dx\,dy\,dz$ | tres micros | 
| circular en el plano | $(r, \theta)$ | $r\,dr\,d\theta$ | normal 2D | 
| alrededor de un eje | $(r, \theta, z)$ | $r\,dr\,d\theta\,dz$ | paraboloide | 
| alrededor de un punto | $(\rho, \varphi, \theta)$ | $\rho^{2}\sin\varphi\,d\rho\,d\varphi\,d\theta$ | bola, normal 3D | 
| elíptica / lineal | $x = Au + b$ | $\vert \det A \vert\,du$ | normal $N(\mu, \Sigma)$ | 

**Regla práctica:** elegir las coordenadas que simplifican a la vez la región y el integrando. Todas son casos del mismo teorema:

$$
dV_{\text{nuevo}} = \vert \det DT \vert\,du\,dv\,dw.
$$

**Errores frecuentes:** olvidar el factor $r$ o $\rho^{2}\sin\varphi$; usar $\theta$ en vez de $\varphi$ en un cono; límites que no corresponden al orden de integración.

### Mapa del capítulo 4: la matemática

* **Clase 17:** sumas de Riemann, integral doble.

* **Clase 18:** Fubini, regiones tipo I/II, cambio de orden.

* **Clase 19:** polares, $\int e^{-x^{2}} = \sqrt{\pi}$.

* **Clase 20:** cambio de variables en el plano $\vert \det DT \vert$.

* **Clase 21:** integral triple, cambio de variables, cilíndricas.

* **Clase 22:** esféricas, $\mathbb{R}^{3}$ y dimensión alta.

**Tres ideas que atraviesan el capítulo:**

1. **Integrar** $=$ sumar $\text{densidad local} \times \text{volumen local}$ (Riemann), en $1, 2, 3$ o $n$ dimensiones.

2. **Fubini:** una integral múltiple se calcula como integrales de una variable sucesivas.

3. **Cambio de variables:** el volumen local se corrige por $\vert \det DT \vert$; polares, cilíndricas, esféricas y transformaciones lineales son casos particulares.

### Mapa del capítulo 4: los datos

$\text{datos} \rightarrow \text{histograma} \rightarrow \text{densidad } p \rightarrow \text{integrales} = \text{probabilidades}$

| Pregunta de datos | Herramienta | 
| ----- | ----- | 
| ¿Qué fracción cae en una región? | $\mathbb{P}(D) = \iint_{D} p\,dA$ (Clases 17-18) | 
| ¿Cómo se distribuye sólo la altura? | marginal $p_{X} = \int p\,dy$ (Clase 18) | 
| ¿Qué tienen en común todas las campanas? | normal estándar, $\int e^{-x^{2}} = \sqrt{\pi}$ (Clase 19) | 
| ¿Qué pasa al estandarizar o rotar? | densidad de $AX + b$, $N(\mu, \Sigma)$, elipses $=$ PCA (Clase 20) | 
| ¿Por qué falla $k$-NN en dimensión alta? | esféricas, bolas en $\mathbb{R}^{n}$, concentración en $\sqrt{n}$ (Clase 22) | 

## Ejercicios y Resumen

### Ejercicios

1. Escriba en esféricas la esfera $x^{2} + y^{2} + z^{2} = 4z$ y el cono $z = \sqrt{3(x^{2} + y^{2})}$.

2. Calcule el volumen del sólido sobre el cono $\varphi = \frac{\pi}{4}$ y dentro de la esfera $\rho = 2$.

3. Calcule $\iiint_{B_{1}} (x^{2} + y^{2} + z^{2})\,dV$ sobre la bola unitaria.

4. Calcule el volumen del elipsoide $\frac{x^{2}}{4} + \frac{y^{2}}{9} + z^{2} \le 1$ usando esféricas adaptadas.

5. Con las tres micros, calcule $\mathbb{P}(T_{1} + T_{2} + T_{3} \le 5)$.

#### Respuestas

1. $\rho = 4\cos\varphi$; $\varphi = \frac{\pi}{6}$.

2. $\int_{0}^{2\pi}\int_{0}^{\pi/4}\int_{0}^{2} \rho^{2}\sin\varphi\,d\rho\,d\varphi\,d\theta = \frac{16\pi}{3}\left(1 - \frac{\sqrt{2}}{2}\right) \approx 4.91$.

3. $\int_{0}^{2\pi}\int_{0}^{\pi}\int_{0}^{1} \rho^{4}\sin\varphi\,d\rho\,d\varphi\,d\theta = \frac{4\pi}{5}$.

4. $a = 2$, $b = 3$, $c = 1$: $\frac{4}{3}\pi \cdot 6 = 8\pi$.

5. $\frac{125/6}{1000} = \frac{1}{48} \approx 0.021$.

### Resumen

* **Esféricas:** $x = \rho\sin\varphi\cos\theta$, $y = \rho\sin\varphi\sin\theta$, $z = \rho\cos\varphi$, $dV = \rho^{2}\sin\varphi\,d\rho\,d\varphi\,d\theta$.

* Esferas por el origen, conos y planos tienen ecuaciones simples en esféricas ($\rho = 2\cos\varphi$, $\varphi = \frac{\pi}{4}$, $\rho = \frac{1}{\cos\varphi}$).

* **Esféricas adaptadas** $x = a\rho\sin\varphi\cos\theta, \dots$: jacobiano $abc\,\rho^{2}\sin\varphi$; el elipsoide tiene volumen $\frac{4}{3}\pi abc$.

* **En** $\mathbb{R}^{3}$**:** densidad conjunta, independencia $=$ densidad producto; bola uniforme: $\mathbb{P}(\rho \le r) = (r/R)^{3}$.

* **Próximo capítulo:** análisis de Fourier.