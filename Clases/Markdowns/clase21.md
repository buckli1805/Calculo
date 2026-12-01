# Clase 21: Integrales triples, cambio de variables y coordenadas cilíndricas

**Cálculo para Ciencia de Datos**
Capítulo 4. Integración en varias variables.
Eduardo Cerpa
Instituto de Ingeniería Matemática y Computacional
Facultad de Matemáticas
Pontificia Universidad Católica de Chile
2do semestre 2026

## En la clase anterior

* **Cambio de variables general:** si $T : D^{*} \rightarrow D$ es biyectiva y de clase $C^{1}$ con $\det DT \neq 0$,
  

  $$
  \iint_{D} f(x,y)\,dA = \iint_{D^{*}} f(T(u,v))\,\vert \det DT(u,v) \vert\,du\,dv.
  $$

* $\vert \det DT \vert$ es el factor por el cual $T$ multiplica las áreas pequeñas.

* **Densidad de una transformación:** si $Y = AX + b$ con $A$ invertible,
  

  $$
  p_{Y}(y) = \frac{p_{X}(A^{-1}(y - b))}{\vert \det A \vert}.
  $$

Hasta ahora siempre trabajamos con dos variables, por ejemplo altura y peso, para describir una población.

## Objetivos de la Clase 21

1. Definir la integral triple mediante sumas de Riemann sobre cajas y calcularla con el Teorema de Fubini.

2. Describir sólidos como regiones elementales respecto a los planos $xy$, $yz$ y $xz$.

3. Enunciar el Teorema de cambio de variables para integrales triples.

4. Usar coordenadas cilíndricas cuando el sólido tiene simetría alrededor de un eje.

## Definición de integral triple y Teorema de Fubini

### Particiones de una caja

Las integrales de funciones de tres variables se definen igual que las de dos variables. Sean:

$$
\mathcal{P}_{1} = \{x_{0}, x_{1}, \dots, x_{m}\}, \qquad \mathcal{P}_{2} = \{y_{0}, y_{1}, \dots, y_{n}\}, \qquad \mathcal{P}_{3} = \{z_{0}, z_{1}, \dots, z_{l}\}
$$

particiones regulares de $[a,b]$, $[c,d]$ y $[p,q]$. Ellas dividen la caja $B = [a,b] \times [c,d] \times [p,q]$ en cajas pequeñas:

$$
B_{ijk} = [x_{i-1}, x_{i}] \times [y_{j-1}, y_{j}] \times [z_{k-1}, z_{k}], \qquad \Delta V_{ijk} = \Delta x_{i}\,\Delta y_{j}\,\Delta z_{k}.
$$

### Definición de integral triple

**Definición.** Sea $f : [a,b] \times [c,d] \times [p,q] \rightarrow \mathbb{R}$. Diremos que $f$ es integrable sobre $B = [a,b] \times [c,d] \times [p,q]$ si el límite:

$$
\lim_{m,n,l \rightarrow \infty} \sum_{i,j,k}^{m,n,l} f(c_{ijk})\,\Delta x_{i}\,\Delta y_{j}\,\Delta z_{k}
$$

existe y no depende de la elección de los puntos $c_{ijk} \in B_{ijk}$. En ese caso lo denotamos:

$$
\iiint_{B} f(x,y,z)\,dV.
$$

La integral triple comparte con la integral doble:

* el **criterio de integrabilidad:** las funciones continuas en la caja son integrables;

* las **propiedades:** linealidad, aditividad respecto de la región y monotonía;

* el **Teorema de Fubini**.

Si $f = 1$, la integral es el volumen de la región; si $f$ es una densidad de masa, es la masa.

### Teorema de Fubini

**Teorema (Fubini).** Si $f$ es continua en $B = [a,b] \times [c,d] \times [p,q]$, entonces:

$$
\iiint_{B} f\,dV = \int_{p}^{q}\int_{c}^{d}\int_{a}^{b} f(x,y,z)\,dx\,dy\,dz,
$$

y lo mismo vale en cualquiera de los $6$ órdenes de integración.

#### Ejemplo 1

Calcular $\iiint_{[0,1]\times[1,2]\times[-1,1]} (x^{2}y + zy^{2})\,dV$.

Como la función es continua, por Fubini:

$$
\begin{aligned}
\iiint_{[0,1]\times[1,2]\times[-1,1]} (x^{2}y + zy^{2})\,dV &= \int_{-1}^{1}\int_{1}^{2}\int_{0}^{1} (x^{2}y + zy^{2})\,dx\,dy\,dz \\
&= \int_{-1}^{1}\int_{1}^{2} \frac{1}{3}y(3yz + 1)\,dy\,dz \\
&= \int_{-1}^{1} \left(\frac{7}{3}z + \frac{1}{2}\right)dz = 1.
\end{aligned}
$$

## Regiones elementales en $\mathbb{R}^{3}$

### Región elemental respecto al plano $xy$

**Definición.** Una región elemental respecto al plano $xy$ es una región de la forma:

$$
T = \{(x,y,z) \in \mathbb{R}^{3} : (x,y) \in R, \; k_{1}(x,y) \le z \le k_{2}(x,y)\},
$$

donde $R$ es una región elemental de $\mathbb{R}^{2}$ (tipo I o II) y $k_{1}, k_{2}$ son continuas en $R$. En este caso:

$$
\iiint_{T} f(x,y,z)\,dV = \iint_{R} \left(\int_{k_{1}(x,y)}^{k_{2}(x,y)} f(x,y,z)\,dz\right)dA.
$$

> **Receta:** proyectar $T$ sobre el plano $xy$ para obtener $R$; para cada $(x,y) \in R$, ver entre qué superficies se mueve $z$.

### La integral doble que queda

La integral doble sobre $R$ se escribe según el tipo de $R$:

* Si $R$ es de tipo I, $R = \{(x,y) : a \le x \le b, \; g_{1}(x) \le y \le g_{2}(x)\}$:

  $$
  \iiint_{T} f(x,y,z)\,dV = \int_{a}^{b}\int_{g_{1}(x)}^{g_{2}(x)}\int_{k_{1}(x,y)}^{k_{2}(x,y)} f(x,y,z)\,dz\,dy\,dx.
  $$

* Si $R$ es de tipo II, $R = \{(x,y) : c \le y \le d, \; \varphi_{1}(y) \le x \le \varphi_{2}(y)\}$:

  $$
  \iiint_{T} f(x,y,z)\,dV = \int_{c}^{d}\int_{\varphi_{1}(y)}^{\varphi_{2}(y)}\int_{k_{1}(x,y)}^{k_{2}(x,y)} f(x,y,z)\,dz\,dx\,dy.
  $$

> Los límites de cada integral sólo pueden depender de las variables que todavía no se han integrado.

### Regiones elementales respecto a los planos $yz$ y $xz$

De la misma forma, $T$ es una región elemental:

* respecto al plano $yz$ si $T = \{(y,z) \in R, \; k_{1}(y,z) \le x \le k_{2}(y,z)\}$;

* respecto al plano $xz$ si $T = \{(x,z) \in R, \; k_{1}(x,z) \le y \le k_{2}(x,z)\}$.

**Ejercicio.** Escriba $\iiint_{T} f(x,y,z)\,dV$ como integral iterada en cada uno de estos dos casos.

### Ejemplos sobre regiones elementales

#### Ejemplo 2: un elipsoide

Queremos escribir $\iiint_{T} f(x,y,z)\,dV$ donde:

$$
T = \left\{(x,y,z) \in \mathbb{R}^{3} : \frac{x^{2}}{4} + y^{2} + \frac{z^{2}}{9} \le 1\right\}.
$$

Proyectamos $T$ sobre el plano $xy$:

$$
R = \left\{(x,y) \in \mathbb{R}^{2} : \frac{x^{2}}{4} + y^{2} \le 1\right\}.
$$

Para $(x,y) \in R$, despejando $z$ de $\frac{x^{2}}{4} + y^{2} + \frac{z^{2}}{9} = 1$:

$$
-\frac{3}{2}\sqrt{4 - x^{2} - 4y^{2}} \le z \le \frac{3}{2}\sqrt{4 - x^{2} - 4y^{2}}.
$$

Luego:

$$
\iiint_{T} f\,dV = \iint_{R}\int_{-\frac{3}{2}\sqrt{4 - x^{2} - 4y^{2}}}^{\frac{3}{2}\sqrt{4 - x^{2} - 4y^{2}}} f(x,y,z)\,dz\,dA.
$$

**Los dos órdenes en el plano:** la elipse $R$ es a la vez de tipo I y de tipo II:

$$
\begin{aligned}
R &= \left\{(x,y) : -2 \le x \le 2, \; -\sqrt{1 - \frac{x^{2}}{4}} \le y \le \sqrt{1 - \frac{x^{2}}{4}}\right\} \\
&= \left\{(x,y) : -1 \le y \le 1, \; -2\sqrt{1 - y^{2}} \le x \le 2\sqrt{1 - y^{2}}\right\}.
\end{aligned}
$$

Así,

$$
\begin{aligned}
\iiint_{T} f\,dV &= \int_{-2}^{2}\int_{-\sqrt{1 - \frac{x^{2}}{4}}}^{\sqrt{1 - \frac{x^{2}}{4}}}\int_{-\frac{3}{2}\sqrt{4 - x^{2} - 4y^{2}}}^{\frac{3}{2}\sqrt{4 - x^{2} - 4y^{2}}} f(x,y,z)\,dz\,dy\,dx \\
&= \int_{-1}^{1}\int_{-2\sqrt{1 - y^{2}}}^{2\sqrt{1 - y^{2}}}\int_{-\frac{3}{2}\sqrt{4 - x^{2} - 4y^{2}}}^{\frac{3}{2}\sqrt{4 - x^{2} - 4y^{2}}} f(x,y,z)\,dz\,dx\,dy.
\end{aligned}
$$

**Ejercicio.** Describa el mismo elipsoide como región elemental respecto al plano $yz$ y respecto al plano $xz$.

#### Ejemplo 3: un cilindro cortado por un plano

Calcular $\iiint_{T} \sqrt{x^{2} + z^{2}}\,dV$, donde $T$ es la región acotada por el cilindro $x^{2} + z^{2} = 1$ y los planos $y + z = 2$, $y = 0$.

El eje del cilindro es el eje $y$. Conviene ver $T$ como región elemental respecto al plano $xz$:

$$
R = \{(x,z) : x^{2} + z^{2} \le 1\}, \qquad 0 \le y \le 2 - z.
$$

Entonces:

$$
\iiint_{T} \sqrt{x^{2} + z^{2}}\,dV = \iint_{R}\int_{0}^{2-z} \sqrt{x^{2} + z^{2}}\,dy\,dA = \iint_{R} \sqrt{x^{2} + z^{2}}(2 - z)\,dA.
$$

**Terminamos con polares:** la región $R$ es un disco en el plano $xz$. Usamos polares en ese plano:

$$
x = r\cos\theta, \qquad z = r\sin\theta, \qquad 0 \le r \le 1, \qquad 0 \le \theta \le 2\pi.
$$

Entonces $\sqrt{x^{2} + z^{2}} = r$ y $dA = r\,dr\,d\theta$:

$$
\begin{aligned}
\iint_{R} \sqrt{x^{2} + z^{2}}(2 - z)\,dA &= \int_{0}^{2\pi}\int_{0}^{1} r(2 - r\sin\theta)r\,dr\,d\theta \\
&= \int_{0}^{2\pi} \left(\frac{2}{3} - \frac{1}{4}\sin\theta\right)d\theta = \frac{4}{3}\pi.
\end{aligned}
$$

> **Moraleja:** elegir el plano de proyección según la geometría del sólido (aquí, el eje del cilindro) simplifica mucho el cálculo.

#### Ejemplo 4: un cono cerrado por un plano

Calcular $\iiint_{\Omega} (1 + (x^{2} + y^{2})^{2})\,dV$, donde $\Omega$ es la región acotada por el cono $z = \sqrt{x^{2} + y^{2}}$ y el plano $z = 2$.

$\Omega$ es elemental respecto al plano $xy$. El cono y el plano se cortan donde $\sqrt{x^{2} + y^{2}} = 2$, es decir $x^{2} + y^{2} = 4$:

$$
\Omega = \left\{x^{2} + y^{2} \le 4, \; \sqrt{x^{2} + y^{2}} \le z \le 2\right\}.
$$

Con $R = \{x^{2} + y^{2} \le 4\}$:

$$
\iiint_{\Omega} (1 + (x^{2} + y^{2})^{2})\,dV = \iint_{R} (2 - \sqrt{x^{2} + y^{2}})(1 + (x^{2} + y^{2})^{2})\,dA.
$$

**Terminamos con polares:** en polares, $\sqrt{x^{2} + y^{2}} = r$, $0 \le r \le 2$, $0 \le \theta \le 2\pi$:

$$
\begin{aligned}
\iint_{R} (2 - \sqrt{x^{2} + y^{2}})(1 + (x^{2} + y^{2})^{2})\,dA &= \int_{0}^{2\pi}\int_{0}^{2} (2 - r)(1 + r^{4})r\,dr\,d\theta \\
&= 2\pi \int_{0}^{2} (2r - r^{2} + 2r^{5} - r^{6})\,dr \\
&= 2\pi\left(4 - \frac{8}{3} + \frac{64}{3} - \frac{128}{7}\right) = \frac{184}{21}\pi.
\end{aligned}
$$

En los Ejemplos 3 y 4 hicimos dos pasos: (1) Fubini para integrar una variable, (2) cambio a polares en la integral doble. El Teorema de cambio de variables en $\mathbb{R}^{3}$ permite hacer todo de una vez.

## Teorema de cambio de variables en integrales triples

### Enunciado del teorema

**Teorema (cambio de variables).** Sean $D$ y $D^{*}$ regiones elementales de $\mathbb{R}^{3}$. Sea $T : D^{*} \rightarrow D$,

$$
(u,v,w) \mapsto (x(u,v,w), y(u,v,w), z(u,v,w)),
$$

una función de clase $C^{1}$ y biyectiva. Si $f : D \rightarrow \mathbb{R}$ es integrable, entonces:

$$
\iiint_{D} f(x,y,z)\,dx\,dy\,dz = \iiint_{D^{*}} f(T(u,v,w))\left\vert \frac{\partial(x,y,z)}{\partial(u,v,w)} \right\vert du\,dv\,dw,
$$

donde:

$$
\frac{\partial(x,y,z)}{\partial(u,v,w)} = \det DT = \det\begin{pmatrix} \frac{\partial x}{\partial u} & \frac{\partial x}{\partial v} & \frac{\partial x}{\partial w} \\ \frac{\partial y}{\partial u} & \frac{\partial y}{\partial v} & \frac{\partial y}{\partial w} \\ \frac{\partial z}{\partial u} & \frac{\partial z}{\partial v} & \frac{\partial z}{\partial w} \end{pmatrix}.
$$

Igual que en 2D: $\left\vert \frac{\partial(x,y,z)}{\partial(u,v,w)} \right\vert$ es el factor por el cual $T$ multiplica los volúmenes pequeños.

### Ejemplo 5: un paralelepípedo inclinado

Calcular el volumen de:

$$
E = \{(x,y,z) : 0 \le x + y \le 1, \; 0 \le y + z \le 1, \; 0 \le x + z \le 1\}.
$$

Las fronteras sugieren las variables:

$$
u = x + y, \qquad v = y + z, \qquad w = x + z, \qquad \text{con } (u,v,w) \in [0,1]^{3}.
$$

No despejamos $x, y, z$: usamos el jacobiano de la inversa,

$$
\frac{\partial(u,v,w)}{\partial(x,y,z)} = \det\begin{pmatrix} 1 & 1 & 0 \\ 0 & 1 & 1 \\ 1 & 0 & 1 \end{pmatrix} = 2 \implies \frac{\partial(x,y,z)}{\partial(u,v,w)} = \frac{1}{2}.
$$

Entonces:

$$
\text{Vol}(E) = \iiint_{E} dV = \iiint_{[0,1]^{3}} \frac{1}{2}\,du\,dv\,dw = \frac{1}{2}.
$$

En las próximas láminas, los casos más importantes: coordenadas cilíndricas (hoy) y esféricas (próxima clase).

## Coordenadas cilíndricas

### Definición y elemento de volumen

Son coordenadas polares en el plano horizontal más la altura:

$$
x = r\cos\theta, \qquad y = r\sin\theta, \qquad z = z, \qquad \text{con } r \ge 0, \; 0 \le \theta < 2\pi.
$$

La Jacobiana de $T(r,\theta,z)$ es:

$$
DT = \begin{pmatrix} \cos\theta & -r\sin\theta & 0 \\ \sin\theta & r\cos\theta & 0 \\ 0 & 0 & 1 \end{pmatrix},
$$

y $\det DT = r$. Por el Teorema de Cambio de Variables:

$$
dV = r\,dr\,d\theta\,dz.
$$

Geométricamente: la celda tiene lados $dr$, $r\,d\theta$ y $dz$.

Se usan cuando el problema tiene simetría alrededor de un eje: cilindros, paraboloides de revolución, conos.

### Ejemplos en coordenadas cilíndricas

#### Ejemplo 6: volumen bajo un paraboloide

Sólido bajo $z = 4 - x^{2} - y^{2}$ y sobre $z = 0$.

Proyección: $x^{2} + y^{2} \le 4$, el disco de radio $2$.

En cilíndricas, $z = 4 - r^{2}$ y $0 \le \theta \le 2\pi$, $0 \le r \le 2$, $0 \le z \le 4 - r^{2}$:

$$
V = \int_{0}^{2\pi}\int_{0}^{2}\int_{0}^{4-r^{2}} r\,dz\,dr\,d\theta = 2\pi\int_{0}^{2} (4 - r^{2})r\,dr = 2\pi\left[2r^{2} - \frac{r^{4}}{4}\right]_{0}^{2} = 2\pi(8 - 4) = 8\pi.
$$

En cartesianas habría que integrar $\sqrt{4 - x^{2}}$ y potencias en los límites. La simetría circular hace todo más fácil.

#### Ejemplo 7: un cilindro que no está centrado

Calcular $\iiint_{D} (x^{2} + y^{2})\,dx\,dy\,dz$, donde $D$ es la región acotada por el cilindro $x^{2} + (y - 1)^{2} = 1$, el plano $z = 0$ y el paraboloide $z = x^{2} + y^{2}$.

La base en polares: $x^{2} + (y - 1)^{2} = 1 \iff x^{2} + y^{2} = 2y \iff r^{2} = 2r\sin\theta$, es decir $r = 2\sin\theta$, $0 \le \theta \le \pi$.

En cilíndricas: $0 \le \theta \le \pi$, $0 \le r \le 2\sin\theta$, $0 \le z \le r^{2}$, y $x^{2} + y^{2} = r^{2}$:

$$
\begin{aligned}
\iiint_{D} (x^{2} + y^{2})\,dV &= \int_{0}^{\pi}\int_{0}^{2\sin\theta}\int_{0}^{r^{2}} r^{2} \cdot r\,dz\,dr\,d\theta \\
&= \int_{0}^{\pi}\int_{0}^{2\sin\theta} r^{5}\,dr\,d\theta \\
&= \frac{32}{3}\int_{0}^{\pi} \sin^{6}\theta\,d\theta = \frac{32}{3} \cdot \frac{5\pi}{16} = \frac{10}{3}\pi.
\end{aligned}
$$

#### Ejemplo 8: entre dos paraboloides y bajo un cono

Calcular el volumen del sólido encerrado entre los paraboloides $z = x^{2} + y^{2}$ y $z = \frac{1}{4}(x^{2} + y^{2})$, que está debajo del cono $z = \sqrt{x^{2} + y^{2}}$.

*(En la diapositiva 22 se muestra el corte* $x = 0$ *con las tres curvas* $z = r^{2}$*,* $z = \frac{r^{2}}{4}$ *y* $z = r$*, intersecándose en* $r = 1$ *y* $r = 4$*).*

En cilíndricas las tres superficies son:

$$
z = r^{2}, \qquad z = \frac{r^{2}}{4}, \qquad z = r.
$$

Cortes: $r^{2} = r \implies r = 1$; $\frac{r^{2}}{4} = r \implies r = 4$.

Para $0 \le r \le 1$ el techo es $z = r^{2}$; para $1 \le r \le 4$ el techo es el cono $z = r$:

$$
V = \int_{0}^{2\pi}\int_{0}^{1}\int_{r^{2}/4}^{r^{2}} r\,dz\,dr\,d\theta + \int_{0}^{2\pi}\int_{1}^{4}\int_{r^{2}/4}^{r} r\,dz\,dr\,d\theta = \frac{3}{8}\pi + \frac{81}{8}\pi = \frac{21}{2}\pi.
$$

## Ejercicios y Resumen

### Ejercicios

1. Escriba $\iiint_{T} f\,dV$ como integral iterada si $T$ es una región elemental respecto al plano $yz$, y respecto al plano $xz$.

2. Describa el elipsoide $\frac{x^{2}}{4} + y^{2} + \frac{z^{2}}{9} \le 1$ (Ejemplo 2) como región elemental respecto al plano $yz$.

3. Calcule el volumen del sólido dentro del cilindro $x^{2} + y^{2} = 4$, entre los planos $z = 0$ y $z = 4 - y$.

4. Calcule $\iiint_{E} \sqrt{x^{2} + y^{2}}\,dV$, con $E = \{x^{2} + y^{2} \le 1, \; 0 \le z \le x^{2} + y^{2}\}$.

5. Calcule la masa del sólido $0 \le z \le 1 - r^{2}$ (en cilíndricas) con densidad $\delta = 1 + r$.

6. Con el cambio del Ejemplo 5, calcule $\iiint_{E} (x + y + z)\,dV$ sobre el paralelepípedo $E$.

#### Respuestas

1. $\iint_{R}\int_{k_{1}(y,z)}^{k_{2}(y,z)} f\,dx\,dA$ y $\iint_{R}\int_{k_{1}(x,z)}^{k_{2}(x,z)} f\,dy\,dA$.

2. $R = \left\{y^{2} + \frac{z^{2}}{9} \le 1\right\}$, $-2\sqrt{1 - y^{2} - \frac{z^{2}}{9}} \le x \le 2\sqrt{1 - y^{2} - \frac{z^{2}}{9}}$.

3. $\int_{0}^{2\pi}\int_{0}^{2} (4 - r\sin\theta)r\,dr\,d\theta = 16\pi$.

4. $\int_{0}^{2\pi}\int_{0}^{1} r \cdot r^{2} \cdot r\,dr\,d\theta = \frac{2\pi}{5}$.

5. $2\pi\left(\frac{1}{2} - \frac{1}{4} + \frac{1}{3} - \frac{1}{5}\right) = \frac{23\pi}{30} \approx 2.409$.

6. $x + y + z = \frac{u + v + w}{2}$, luego $\iiint_{[0,1]^{3}} \frac{u + v + w}{2} \cdot \frac{1}{2}\,du\,dv\,dw = \frac{3}{8}$.

### Resumen

* La integral triple es el límite de sumas de Riemann sobre cajas $B_{ijk}$; las funciones continuas son integrables y vale Fubini.

* **Regiones elementales respecto a $xy$, $yz$ o $xz$:** se proyecta el sólido sobre un plano y se integra primero la variable restante entre dos superficies.

* **Cambio de variables:** $dx\,dy\,dz = \left\vert \frac{\partial(x,y,z)}{\partial(u,v,w)} \right\vert du\,dv\,dw$.

* **Cilíndricas:** $x = r\cos\theta$, $y = r\sin\theta$, $z = z$, $dV = r\,dr\,d\theta\,dz$. Útiles con simetría alrededor de un eje (cilindros, conos, paraboloides).

* **Próxima clase:** coordenadas esféricas y aplicaciones a probabilidades en $\mathbb{R}^{3}$ y en dimensión alta.