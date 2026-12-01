# Ayudantía 10

Kevin Cardemil
kevin.cardemil@uc.cl

## I. Resumen de Contenido

### Cambio de variables en integrales dobles

Sea $T: D^* \to D$, $T(u, v) = (x(u, v), y(u, v))$, una transformación del plano $(u, v)$ al plano $(x, y)$. Su jacobiano es

$$
\frac{\partial(x, y)}{\partial(u, v)} = \det DT = \det \begin{bmatrix} x_u & x_v \\ y_u & y_v \end{bmatrix}
$$

**Teorema**
Si $T: D^* \to D$ es biyectiva, de clase $C^1$ y $\det DT \neq 0$ en el interior de $D^*$, y $f$ es continua en $D$, entonces

$$
\iint_D f(x, y) \,dx \,dy = \iint_{D^*} f(T(u, v)) \frac{\partial(x, y)}{\partial(u, v)} \,du \,dv.
$$

**Nota**
Polares es el caso $T(r, \theta) = (r \cos \theta, r \sin \theta)$, con $|\det DT| = r$.

### Jacobiano de la inversa

Muchas veces las nuevas variables vienen dadas como $(u, v) = S(x, y)$ y no queremos despejar $x, y$. Como $S \circ T = \text{Id}$, la regla de la cadena da

$$
\frac{\partial(x, y)}{\partial(u, v)} = \left( \frac{\partial(u, v)}{\partial(x, y)} \right)^{-1} \quad \text{(evaluados en puntos correspondientes)}.
$$

### Elipses

Si aparece $x^2/a^2 + y^2/b^2$, el cambio $x = au, y = bv$ (jacobiano $ab$) lleva la elipse $x^2/a^2 + y^2/b^2 \leq 1$ al disco unitario $u^2 + v^2 \leq 1$. Combinándolo con polares se obtienen las **polares elípticas**

$$
x = ar \cos \theta, \quad y = br \sin \theta, \quad \frac{\partial(x, y)}{\partial(r, \theta)} = abr.
$$

### Integrales triples

Si $E \subset \mathbb{R}^3$ es un sólido, $\iiint_E f \,dV$ se define como en dos variables. Con $f = 1$ se obtiene el volumen de $E$, y si $f$ es una densidad de masa, la masa de $E$.

**Nota**
Los límites de cada integral sólo pueden depender de las variables que todavía no se han integrado. Los de la integral de afuera son números.

### Cambio de variables en integrales triples

Si $T: E^* \to E$, $T(u, v, w) = (x, y, z)$, es biyectiva y de clase $C^1$,

$$
\iiint_E f(x, y, z) \,dx \,dy \,dz = \iiint_{E^*} f(T(u, v, w)) \frac{\partial(x, y, z)}{\partial(u, v, w)} \,du \,dv \,dw, \quad \frac{\partial(x, y, z)}{\partial(u, v, w)} = \det \begin{bmatrix} x_u & x_v & x_w \\ y_u & y_v & y_w \\ z_u & z_v & z_w \end{bmatrix}
$$

Aquí $|\det DT|$ es el factor local de cambio de volumen, y el jacobiano de la inversa sigue siendo el inverso del jacobiano.

### Coordenadas cilíndricas

Son polares en el plano $xy$, dejando $z$ igual:

$$
x = r \cos \theta, \quad y = r \sin \theta, \quad z = z, \quad \text{con } dV = r \,dz \,dr \,d\theta.
$$

Si $E = \{\alpha \leq \theta \leq \beta, h_1(\theta) \leq r \leq h_2(\theta), u_1 \leq z \leq u_2 \}$, donde $u_1, u_2$ pueden depender de $r$ y $\theta$,

$$
\iiint_E f \,dV = \int_\alpha^\beta \int_{h_1(\theta)}^{h_2(\theta)} \int_{u_1}^{u_2} f(r \cos \theta, r \sin \theta, z) \,r \,dz \,dr \,d\theta.
$$

**Nota**
Conviene usar cilíndricas cuando $E$ es simétrico alrededor del eje $z$.

### Coordenadas esféricas

Un punto se describe con su distancia al origen $\rho \geq 0$, el mismo ángulo $\theta$ de las cilíndricas y el ángulo $\phi \in [0, \pi]$ que forma con el eje $z$ positivo:

$$
x = \rho \sin \phi \cos \theta, \quad y = \rho \sin \phi \sin \theta, \quad z = \rho \cos \phi,
$$

$$
x^2 + y^2 + z^2 = \rho^2, \quad \sqrt{x^2 + y^2} = \rho \sin \phi, \quad dV = \rho^2 \sin \phi \,d\rho \,d\phi \,d\theta.
$$

Si $E = \{\alpha \leq \theta \leq \beta, c \leq \phi \leq d, g_1 \leq \rho \leq g_2 \}$, donde $g_1, g_2$ pueden depender de $\theta$ y $\phi$,

$$
\iiint_E f \,dV = \int_\alpha^\beta \int_c^d \int_{g_1}^{g_2} f(\rho \sin \phi \cos \theta, \rho \sin \phi \sin \theta, \rho \cos \phi) \,\rho^2 \sin \phi \,d\rho \,d\phi \,d\theta.
$$

## II. Ejercicios

### Problema 1

Una placa delgada tiene la forma de la región elíptica

$$
D = \left\{ (x, y) \in \mathbb{R}^2 : \frac{x^2}{16} + \frac{y^2}{9} \leq 1 \right\}
$$

(a) Considere el cambio $x = 4u, y = 3v$. ¿En qué región $D^*$ del plano $(u, v)$ se transforma $D$? Calcule el jacobiano y, con él, el área de $D$. ¿Cuántas veces más grande es que el área de $D^*$?
(b) La densidad de masa de la placa es $\delta(x, y) = e^{-(x^2/16+y^2/9)}$, mayor en el centro. Calcule la masa de la placa usando las **polares elípticas** $x = 4r \cos \theta, y = 3r \sin \theta$: verifique que el jacobiano es $12r$ y describa $D$ en estas variables. ¿Por qué no conviene usar las polares usuales?

**Solución**

(a) **Región.** Con $x = 4u, y = 3v$ se tiene

$$
\frac{x^2}{16} + \frac{y^2}{9} = \frac{(4u)^2}{16} + \frac{(3v)^2}{9} = \frac{16u^2}{16} + \frac{9v^2}{9} = u^2 + v^2,
$$

así que $D$ corresponde al disco unitario $D^* = \{u^2 + v^2 \leq 1\}$. Denotamos $T(u, v) = (4u, 3v)$.

**Jacobiano y área.**

$$
\frac{\partial(x, y)}{\partial(u, v)} = \det \begin{bmatrix} 4 & 0 \\ 0 & 3 \end{bmatrix} = 12, \quad \text{Área}(D) = \iint_D 1 \,dA = \iint_{D^*} 12 \,du \,dv = 12 \text{ Área}(D^*) = 12\pi.
$$

El área de $D$ es 12 veces la de $D^*$.

(b) **Jacobiano.** Las polares elípticas son el cambio de (a) seguido de polares: $u = r \cos \theta, v = r \sin \theta$. Directamente,

$$
\frac{\partial(x, y)}{\partial(r, \theta)} = \det \begin{bmatrix} 4 \cos \theta & -4r \sin \theta \\ 3 \sin \theta & 3r \cos \theta \end{bmatrix} = 12r \cos^2 \theta + 12r \sin^2 \theta = 12r.
$$

**Región.** Como $x^2/16 + y^2/9 = r^2 \cos^2 \theta + r^2 \sin^2 \theta = r^2$, la condición $x^2/16 + y^2/9 \leq 1$ es $r \leq 1$:

$$
D = \{0 \leq r \leq 1, 0 \leq \theta < 2\pi\}.
$$

En estas variables $D$ es un rectángulo, y las curvas $r = \text{cte}$ son elipses «paralelas» al borde.

**Masa.** El integrando es $\delta = e^{-r^2}$, así que

$$
M = \iint_D \delta \,dA = \int_0^{2\pi} \int_0^1 e^{-r^2} \cdot 12r \,dr \,d\theta = 2\pi \cdot 12 \left[ -\frac{e^{-r^2}}{2} \right]_0^1 = 12\pi \left( 1 - \frac{1}{e} \right) \approx 23.83.
$$

¿Por qué no polares usuales? Con $x = r \cos \theta, y = r \sin \theta$, el borde de $D$ es

$$
\frac{r^2 \cos^2 \theta}{16} + \frac{r^2 \sin^2 \theta}{9} = 1 \iff r^2 \frac{9 \cos^2 \theta + 16 \sin^2 \theta}{144} = 1 \iff r = \frac{12}{\sqrt{9 \cos^2 \theta + 16 \sin^2 \theta}},
$$

un límite que depende de $\theta$, y el integrando $e^{-r^2(9 \cos^2 \theta+16 \sin^2 \theta)/144}$ no se simplifica.

### Problema 2

Sea $E$ el sólido limitado por el cilindro parabólico $y = x^2$ y los planos $z = 0$ e $y + z = 1$.

(a) Dibuje la proyección de $E$ sobre el plano $xy$, describa $E$ como región elemental respecto al plano $xy$ y calcule su volumen.
(b) Describa $E$ como región elemental respecto al plano $yz$ y vuelva a calcular el volumen.
(c) Calcule $\iiint_E z \,dV$. ¿Qué orden de integración conviene, el de (a) o el de (b)?

**Solución**

(a) $E$ está sobre el piso $z = 0$ y bajo la pendiente inclinada $z = 1 - y$. La pendiente toca el piso en la recta $y = 1$, así que $E$ vive en $y \leq 1$, y además $y \geq x^2$ (del lado del cilindro que contiene al eje $y$ positivo). La altura máxima es $z = 1$ (en el origen).

**Proyección sobre $xy$.** Es la región entre la parábola $y = x^2$ y la recta $y = 1$, que se cortan en $x = \pm 1$:

$$
R_{xy} = \{-1 \leq x \leq 1, x^2 \leq y \leq 1\}, \quad E = \{(x, y) \in R_{xy}, 0 \leq z \leq 1 - y\}.
$$

**Volumen.** Integrando primero en $z$ (la altura de la pendiente (del «techo») sobre el piso es $1 - y$):

$$
\text{Vol}(E) = \int_{-1}^1 \int_{x^2}^1 \int_0^{1-y} \,dz \,dy \,dx = \int_{-1}^1 \int_{x^2}^1 (1 - y) \,dy \,dx = \int_{-1}^1 \left[ -\frac{(1 - y)^2}{2} \right]_{y=x^2}^{y=1} \,dx
$$

$$
= \int_{-1}^1 \frac{(1 - x^2)^2}{2} \,dx = \frac{1}{2} \int_{-1}^1 (1 - 2x^2 + x^4) \,dx = 1 - \frac{2}{3} + \frac{1}{5} = \frac{8}{15}.
$$

(b) **Proyección sobre $yz$.** Ahora se integra primero en $x$. Para un punto $(y, z)$ fijo, $x$ se mueve donde $x^2 \leq y$, es decir, $-\sqrt{y} \leq x \leq \sqrt{y}$. Las otras condiciones, $z \geq 0$ e $y + z \leq 1$ (con $y \geq 0$, que es necesario para que sea posible $x$), dicen que $(y, z)$ está en el triángulo de la figura derecha:

$$
R_{yz} = \{0 \leq y \leq 1, 0 \leq z \leq 1 - y\}, \quad E = \{(y, z) \in R_{yz}, -\sqrt{y} \leq x \leq \sqrt{y}\}.
$$

**Volumen.**

$$
\text{Vol}(E) = \int_0^1 \int_0^{1-y} \int_{-\sqrt{y}}^{\sqrt{y}} \,dx \,dz \,dy = \int_0^1 \int_0^{1-y} 2\sqrt{y} \,dz \,dy
$$

$$
= \int_0^1 2\sqrt{y}(1 - y) \,dy = 2 \left( \frac{2}{3} - \frac{2}{5} \right) = \frac{8}{15}.
$$

(c) **Orden.** Conviene el orden del inciso (b): la integral en $x$ sólo aporta el factor $2\sqrt{y}$ y después queda un polinomio en $\sqrt{y}$:

$$
\iiint_E z \,dV = \int_0^1 \int_0^{1-y} \int_{-\sqrt{y}}^{\sqrt{y}} z \,dx \,dz \,dy = \int_0^1 \int_0^{1-y} 2\sqrt{y} z \,dz \,dy = \int_0^1 \sqrt{y}(1 - y)^2 \,dy.
$$

Desarrollando $(1 - y)^2 = 1 - 2y + y^2$:

$$
\int_0^1 (y^{1/2} - 2y^{3/2} + y^{5/2}) \,dy = \frac{2}{3} - \frac{4}{5} + \frac{2}{7} = \frac{70 - 84 + 30}{105} = \frac{16}{105}.
$$

En el orden de (a) se llega a

$$
\int_{-1}^1 \int_{x^2}^1 \int_0^{1-y} z \,dz \,dy \,dx = \int_{-1}^1 \int_{x^2}^1 \frac{(1 - y)^2}{2} \,dy \,dx
$$

$$
= \int_{-1}^1 \left[ -\frac{(1 - y)^3}{6} \right]_{y=x^2}^{y=1} \,dx = \frac{1}{6} \int_{-1}^1 (1 - x^2)^3 \,dx
$$

$$
= \frac{1}{3} \int_0^1 (1 - 3x^2 + 3x^4 - x^6) \,dx = \frac{1}{3} \left( 1 - 1 + \frac{3}{5} - \frac{1}{7} \right) = \frac{16}{105},
$$

que también sale, pero hay que desarrollar un cubo.

### Problema 3

Se perfora una esfera de radio 2 con un taladro de radio 1 a lo largo del eje $z$. El sólido que queda es

$$
E = \{(x, y, z) \in \mathbb{R}^3 : x^2 + y^2 + z^2 \leq 4, x^2 + y^2 \geq 1\}.
$$

(a) Dibuje el corte de $E$ con el plano $y = 0$. Describa $E$ en coordenadas cilíndricas y calcule su volumen.
(b) Calcule el volumen del material que se removió y verifique que, sumado con el de (a), se obtiene el volumen de la esfera.

**Solución**

(a) **Corte.** Con $y = 0$ queda $x^2 + z^2 \leq 4$ y $|x| \geq 1$: el disco de radio 2 sin la franja vertical $|x| < 1$ (el taladro). La franja y la circunferencia se cortan en $z^2 = 4 - 1$, es decir, $z = \pm\sqrt{3}$.

En rojo claro, la parte removida; en el corte, a distancia $r$ del eje, $z$ va de $-\sqrt{4 - r^2}$ a $\sqrt{4 - r^2}$ (que es lo que se ve con la franja vertical rosado oscuro).

**En cilíndricas.** $x^2 + y^2 = r^2$, así que la esfera es $r^2 + z^2 \leq 4$, es decir, $|z| \leq \sqrt{4 - r^2}$, y el exterior del taladro es $r \geq 1$. Como $E$ da toda la vuelta alrededor del eje $z$:

$$
E = \{0 \leq \theta \leq 2\pi, 1 \leq r \leq 2, -\sqrt{4 - r^2} \leq z \leq \sqrt{4 - r^2}\}.
$$

**Volumen.** Con $dV = r \,dz \,dr \,d\theta$:

$$
\text{Vol}(E) = \int_0^{2\pi} \int_1^2 \int_{-\sqrt{4-r^2}}^{\sqrt{4-r^2}} r \,dz \,dr \,d\theta = 2\pi \int_1^2 2r\sqrt{4 - r^2} \,dr.
$$

Con la sustitución $s = 4 - r^2$, $ds = -2r \,dr$ ($r = 1 \to s = 3, r = 2 \to s = 0$):

$$
\int_1^2 2r\sqrt{4 - r^2} \,dr = \int_3^0 -\sqrt{s} \,ds = \int_0^3 \sqrt{s} \,ds = \left[ \frac{2}{3} s^{3/2} \right]_0^3 = \frac{2}{3} 3^{3/2} = 2\sqrt{3}.
$$

Luego

$$
\text{Vol}(E) = 2\pi \cdot 2\sqrt{3} = 4\sqrt{3}\pi \approx 21.77.
$$

En cartesianas habría que describir el exterior de un círculo con cortes (dividiendo en trozos) e integrar raíces: la *simetría* alrededor del eje $z$ es la que hace fácil el cálculo.

(b) **Parte removida.** Es la misma descripción con $0 \leq r \leq 1$:

$$
\text{Vol}_{\text{rem}} = 2\pi \int_0^1 2r\sqrt{4 - r^2} \,dr = 2\pi \int_3^4 \sqrt{s} \,ds = 2\pi \left[ \frac{2}{3} s^{3/2} \right]_3^4 = \frac{4\pi}{3}(8 - 3\sqrt{3}) \approx 11.74.
$$

**Verificación.**

$$
\text{Vol}(E) + \text{Vol}_{\text{rem}} = 4\sqrt{3}\pi + \frac{32\pi}{3} - 4\sqrt{3}\pi = \frac{32\pi}{3} = \frac{4}{3}\pi \cdot 2^3,
$$

que es el volumen de la esfera de radio 2. El taladro remueve un $1 - (4\sqrt{3}\pi)/(32\pi/3) = 1 - (3\sqrt{3})/8 \approx 35\%$ de la esfera, aunque su radio es la mitad: el material cerca del eje es justo donde la esfera es más alta.

### Problema 4

Sea $E$ el «cono de helado» que queda dentro de la esfera de radio 2 y sobre el cono $z = \sqrt{x^2 + y^2}$:

$$
E = \{(x, y, z) \in \mathbb{R}^3 : \sqrt{x^2 + y^2} \leq z, x^2 + y^2 + z^2 \leq 4\}.
$$

(a) Escriba en esféricas la esfera $x^2 + y^2 + z^2 = 4$ y el cono $z = \sqrt{x^2 + y^2}$.
(b) Fije un ángulo $\theta$. ¿Para qué valores de $\phi$ el rayo atraviesa $E$? Para esos valores, ¿en qué valor de $\rho$ entra el rayo a $E$ y en cuál sale?
(c) ¿Por qué $\theta$ recorre todo el intervalo $[0, 2\pi]$? Describa $E$ en esféricas y calcule su volumen.
(d) Plantee el mismo volumen en coordenadas cilíndricas y verifique su resultado. ¿Qué coordenadas convienen para este sólido? ¿Por qué?

**Solución**

(a) **Esfera.** $x^2 + y^2 + z^2 = \rho^2$, así que la esfera es $\rho^2 = 4$, es decir, $\rho = 2$.
**Cono.** En esféricas, $z = \rho \cos \phi$ y $\sqrt{x^2 + y^2} = \rho \sin \phi$. El cono es $\rho \cos \phi = \rho \sin \phi$, es decir, $\tan \phi = 1$:

$$
\phi = \frac{\pi}{4}.
$$

Todos sus puntos forman el mismo ángulo con el eje $z$, así que en esféricas el cono es simplemente $\phi = \text{cte}$.

(b) **¿Para qué $\phi$?** Un punto de $E$ cumple $\sqrt{x^2 + y^2} \leq z$, es decir, $\rho \sin \phi \leq \rho \cos \phi$. Para $\rho > 0$ esto es $\tan \phi \leq 1$ con $\cos \phi > 0$:

$$
0 \leq \phi \leq \frac{\pi}{4}.
$$

Un rayo más inclinado ($\phi > \pi/4$) va por fuera del cono.
**Nota importante:** visualmente podría creerse que $\phi$ va de $-\pi/4$ a $\pi/4$. Sin embargo, dado que $\theta$ varía de $0$ a $2\pi$, estaríamos considerando dos veces el área del «abanico» (el corte del cono de helado). Al restringir $\phi \geq 0$ no contamos de más el área. (En general, basta con asumir que $\phi$ sólo puede tomar valores desde $0$ hasta $\pi$ y luego restringir según el problema.)
**Entrada y salida.** Para esos ángulos, el rayo entra a $E$ en el vértice, $\rho = 0$, y sale por la esfera, en $\rho = 2$.

(c) **¿Por qué todo $\theta$?** Las condiciones que definen $E$ sólo dependen de $x^2 + y^2$ y de $z$, que no cambian al girar alrededor del eje $z$: $E$ es simétrico alrededor de ese eje. En esféricas, ninguna condición involucra a $\theta$. Por lo tanto,

$$
E = \left\{ 0 \leq \theta \leq 2\pi, 0 \leq \phi \leq \frac{\pi}{4}, 0 \leq \rho \leq 2 \right\}.
$$

**Volumen.** Todos los límites son constantes, así que la integral se separa en un producto:

$$
\text{Vol}(E) = \int_0^{2\pi} \int_0^{\pi/4} \int_0^2 \rho^2 \sin \phi \,d\rho \,d\phi \,d\theta = \left( \int_0^{2\pi} \,d\theta \right) \left( \int_0^{\pi/4} \sin \phi \,d\phi \right) \left( \int_0^2 \rho^2 \,d\rho \right)
$$

$$
= 2\pi \left( [-\cos \phi]_0^{\pi/4} \right) \left( \left[ \frac{\rho^3}{3} \right]_0^2 \right) = 2\pi \left( 1 - \frac{\sqrt{2}}{2} \right) \left( \frac{8}{3} \right) = \frac{8\pi}{3}(2 - \sqrt{2}) \approx 4.91.
$$

(d) **En cilíndricas.** El cono $z = r$ corta a la esfera $r^2 + z^2 = 4$ donde $2r^2 = 4$, es decir, $r = \sqrt{2}$. Para $r \leq \sqrt{2}$, el sólido va desde el cono hasta la esfera:

$$
E = \{0 \leq \theta \leq 2\pi, 0 \leq r \leq \sqrt{2}, r \leq z \leq \sqrt{4 - r^2}\}.
$$

Entonces

$$
\text{Vol}(E) = \int_0^{2\pi} \int_0^{\sqrt{2}} \int_r^{\sqrt{4-r^2}} r \,dz \,dr \,d\theta = 2\pi \int_0^{\sqrt{2}} (\sqrt{4 - r^2} - r)r \,dr = 2\pi \left[ -\frac{1}{3}(4 - r^2)^{3/2} - \frac{r^3}{3} \right]_0^{\sqrt{2}}
$$

$$
= 2\pi \left( -\frac{1}{3}(4 - 2)^{3/2} - \frac{(\sqrt{2})^3}{3} - \left( -\frac{1}{3}(4)^{3/2} - 0 \right) \right) = 2\pi \left( -\frac{2\sqrt{2}}{3} - \frac{2\sqrt{2}}{3} + \frac{8}{3} \right) = \frac{8\pi}{3}(2 - \sqrt{2}).
$$

**¿Qué coordenadas convienen? Las esféricas.** Las dos superficies que limitan $E$ son de la forma $\rho = \text{cte}$ y $\phi = \text{cte}$, así que $E$ es una «caja» en esféricas y la integral se separa (¡recuerden que esto es una propiedad de las integrales múltiples!). En cilíndricas hay que encontrar dónde se cortan el cono y la esfera, y el límite superior en $z$ depende de $r$.

### Problema 5 (Propuesto)

Este problema es la continuación en $\mathbb{R}^3$ del Problema 1.
Un balón de rugby se modela como el elipsoide

$$
E = \left\{ (x, y, z) \in \mathbb{R}^3 : \frac{x^2}{16} + \frac{y^2}{9} + \frac{z^2}{4} \leq 1 \right\}.
$$

(a) Considere el cambio $x = 4u, y = 3v, z = 2w$. Calcule el jacobiano y muestre que $E$ se transforma en la bola unitaria $B = \{u^2 + v^2 + w^2 \leq 1\}$. Calcule el volumen de $B$ en coordenadas cilíndricas (como en el Problema 3) y deduzca el volumen de $E$.
(b) Verifique el volumen de $E$ con cortes horizontales: muestre que el corte de $E$ a altura $z$ es una elipse como la del Problema 1, calcule su área con el Problema 1(a) e integre en $z$.
(c) Si la densidad de masa del balón es $\delta(x, y, z) = 1 - (x^2/16 + y^2/9 + z^2/4)$, calcule su masa.

### Problema 6 (Propuesto)

Un pisapapeles de vidrio tiene la forma del tetraedro $E$ limitado por los planos coordenados y el plano $x + y + z = 2$ (en centímetros). El vidrio es más denso hacia arriba: su densidad es

$$
\delta(x, y, z) = 1 + z \quad (\text{g/cm}^3).
$$

(a) Integrando primero en $z$: dibuje la proyección de $E$ sobre el plano $xy$, escriba los límites de integración y calcule la masa del pisapapeles.
(b) Calcule de nuevo la masa integrando al final en $z$: muestre que el corte de $E$ a altura $z$ es un triángulo, calcule su área $A(z)$ y explique por qué, como $\delta$ sólo depende de $z$, la masa es

$$
M = \int_0^2 (1 + z)A(z) \,dz.
$$

(c) Compare con la masa que tendría el pisapapeles si el vidrio fuera homogéneo, con densidad $1\text{g/cm}^3$.

### Problema 7 (Propuesto)

Una pecera esférica de radio 2 dm tiene agua hasta una altura de 1 dm, medida desde el fondo.

(a) Calcule el volumen de agua, en litros, usando coordenadas esféricas.
(b) Verifique su resultado usando coordenadas cilíndricas.
(c) Si el agua llega a una altura $h$, con $0 < h < 2$, muestre que el volumen de agua es $V(h) = \pi h^2(6 - h)/3$. ¿Qué fracción de la pecera está llena cuando $h = 1$?
