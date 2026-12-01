# Ayudantía 10

Kevin Cardemil
kevin.cardemil@uc.cl

## I. Resumen de Contenido

### Cambio de variables en integrales dobles

Sea $T : D^* \to D, T(u, v) = (x(u, v), y(u, v))$, una transformación del plano $(u, v)$ al plano $(x, y)$. Su jacobiano es

$$
\frac{\partial(x, y)}{\partial(u, v)} = \det DT = \det \begin{pmatrix} x_u & x_v \\ y_u & y_v \end{pmatrix}
$$

#### Teorema

Si $T : D^* \to D$ es biyectiva, de clase C¹ y $\det DT \ne 0$ en el interior de $D^*$, y $f$ es continua en $D$, entonces

$$
\iint_D f(x, y) \,dx \,dy = \iint_{D^*} f(T(u, v)) \frac{\partial(x, y)}{\partial(u, v)} \,du \,dv.
$$

> Nota
> Polares es el caso $T(r, \theta) = (r \cos \theta, r \sin \theta)$, con $|\det DT| = r$.

#### Jacobiano de la inversa.

Muchas veces las nuevas variables vienen dadas como $(u, v) = S(x, y)$ y no queremos despejar $x, y$. Como $S \circ T = \text{Id}$, la regla de la cadena da

$$
\frac{\partial(x, y)}{\partial(u, v)} = \left(\frac{\partial(u, v)}{\partial(x, y)}\right)^{-1}
$$

(evaluados en puntos correspondientes).

#### Elipses.

Si aparece $x^2/a^2 + y^2/b^2$, el cambio $x = au, y = bv$ (jacobiano $ab$) lleva la elipse $x^2/a^2 + y^2/b^2 \le 1$ al disco unitario $u^2 + v^2 \le 1$. Combinándolo con polares se obtienen las **polares elípticas**

$$
x = ar \cos \theta, \quad y = br \sin \theta, \quad \frac{\partial(x, y)}{\partial(r, \theta)} = abr.
$$

### Integrales triples

Si $E \subset \mathbb{R}^3$ es un sólido, $\iiint_E f \,dV$ se define como en dos variables. Con $f = 1$ se obtiene el volumen de $E$, y si $f$ es una densidad de masa, la masa de $E$.

> Nota
> Los límites de cada integral sólo pueden depender de las variables que todavía no se han integrado. Los de la integral de afuera son números.

### Cambio de variables en integrales triples

Si $T : E^* \to E, T(u, v, w) = (x, y, z)$, es biyectiva y de clase C¹,

$$
\iiint_E f(x, y, z) \,dx \,dy \,dz = \iiint_{E^*} f(T(u, v, w)) \frac{\partial(x, y, z)}{\partial(u, v, w)} \,du \,dv \,dw,
$$

$$
\frac{\partial(x, y, z)}{\partial(u, v, w)} = \det \begin{pmatrix} x_u & x_v & x_w \\ y_u & y_v & y_w \\ z_u & z_v & z_w \end{pmatrix}
$$

Aquí $\det DT$ es el factor local de cambio de volumen, y el jacobiano de la inversa sigue siendo el inverso del jacobiano.

### Coordenadas cilíndricas

Son polares en el plano $xy$, dejando $z$ igual:

$$
x = r \cos \theta, \quad y = r \sin \theta, \quad z = z, \quad \text{con } dV = r \,dz \,dr \,d\theta.
$$

Si $E = \{\alpha \le \theta \le \beta, h_1(\theta) \le r \le h_2(\theta), u_1 \le z \le u_2 \}$, donde $u_1, u_2$ pueden depender de $r$ y $\theta$,

$$
\iiint_E f \,dV = \int_\alpha^\beta \int_{h_1(\theta)}^{h_2(\theta)} \int_{u_1}^{u_2} f(r \cos \theta, r \sin \theta, z) \,r \,dz \,dr \,d\theta.
$$

> Nota
> Conviene usar cilíndricas cuando $E$ es simétrico alrededor del eje $z$.

## II. Ejercicios

### Problema 1

Una placa delgada tiene la forma de la región elíptica

$$
D = \left\{(x,y) \in \mathbb{R}^2: \frac{x^2}{16} + \frac{y^2}{9} \le 1\right\}.
$$

(a) Considere el cambio $x = 4u, y = 3v$. ¿En qué región $D^*$ del plano $(u, v)$ se transforma $D$? Calcule el jacobiano y, con él, el área de $D$. ¿Cuántas veces más grande es que el área de $D^*$?
(b) La densidad de masa de la placa es $\rho(x, y) = e^{-(x^2/16+y^2/9)}$, mayor en el centro. Calcule la masa de la placa usando las **polares elípticas** $x = 4r \cos \theta, y = 3r \sin \theta$: verifique que el jacobiano es $12r$ y describa $D$ en estas variables. ¿Por qué no conviene usar las polares usuales?

### Problema 2

Sea $E$ el sólido limitado por el cilindro parabólico $y = x^2$ y los planos $z = 0$ e $y + z = 1$.

(a) Dibuje la proyección de $E$ sobre el plano $xy$, describa $E$ como región elemental respecto al plano $xy$ y calcule su volumen.
(b) Describa $E$ como región elemental respecto al plano $yz$ y vuelva a calcular el volumen.
(c) Calcule $\iiint_E z \,dV$. ¿Qué orden de integración conviene, el de (a) o el de (b)?

### Problema 3

Se perfora una esfera de radio 2 con un taladro de radio 1 a lo largo del eje $z$. El sólido que queda es

$$
E = \{(x, y, z) \in \mathbb{R}^3 : x^2 + y^2 + z^2 \le 4, x^2 + y^2 \ge 1\}.
$$

(a) Dibuje el corte de $E$ con el plano $y = 0$. Describa $E$ en coordenadas cilíndricas y calcule su volumen.
(b) Calcule el volumen del material que se removió y verifique que, sumado con el de (a), se obtiene el volumen de la esfera.

### Problema 4 (Propuesto)

Este problema es la continuación en $\mathbb{R}^3$ del Problema 1.
Un balón de rugby se modela como el elipsoide

$$
E = \left\{(x, y, z) \in \mathbb{R}^3 : \frac{x^2}{16} + \frac{y^2}{9} + \frac{z^2}{4} \le 1\right\}.
$$

(a) Considere el cambio $x = 4u, y = 3v, z = 2w$. Calcule el jacobiano y muestre que $E$ se transforma en la bola unitaria $B = \{u^2 + v^2 + w^2 \le 1\}$. Calcule el volumen de $B$ en coordenadas cilíndricas (como en el Problema 3) y deduzca el volumen de $E$.
(b) Verifique el volumen de $E$ con cortes horizontales: muestre que el corte de $E$ a altura $z$ es una elipse como la del Problema 1, calcule su área con el Problema 1(a) e integre en $z$.
(c) Si la densidad de masa del balón es $\rho(x, y, z) = 1 - (x^2/16 + y^2/9 + z^2/4)$, calcule su masa.

### Problema 5 (Propuesto)

Un pisapapeles de vidrio tiene la forma del tetraedro $E$ limitado por los planos coordenados y el plano $x + y + z = 2$ (en centímetros). El vidrio es más denso hacia arriba: su densidad es

$$
\rho(x, y, z) = 1 + z \quad (\text{g/cm}^3).
$$

(a) Integrando primero en $z$: dibuje la proyección de $E$ sobre el plano $xy$, escriba los límites de integración y calcule la masa del pisapapeles.
(b) Calcule de nuevo la masa integrando al final en $z$: muestre que el corte de $E$ a altura $z$ es un triángulo, calcule su área $A(z)$ y explique por qué, como $\rho$ sólo depende de $z$, la masa es

$$
M = \int_0^2 (1 + z)A(z) \,dz.
$$

(c) Compare con la masa que tendría el pisapapeles si el vidrio fuera homogéneo, con densidad $1 \text{g/cm}^3$.
