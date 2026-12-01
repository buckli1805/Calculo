Cálculo para Ciencia de Datos
(IMT2220)

Ayudantía 9

# Ayudantía 9

Kevin Cardemil
kevin.cardemil@uc.cl

# I. Resumen de Contenido

## Regiones que dependen de la otra variable

Cuando la región $D$ no es un rectángulo, los límites de la integral de adentro dependen de la otra variable.

*   **Tipo I** (cortes verticales): si $D = \{a \le x \le b, g_1(x) \le y \le g_2(x)\}$, entonces
    $$ \iint_D f \, dA = \int_a^b \int_{g_1(x)}^{g_2(x)} f(x, y) \, dy \, dx. $$
*   **Tipo II** (cortes horizontales): si $D = \{c \le y \le d, h_1(y) \le x \le h_2(y)\}$, entonces
    $$ \iint_D f \, dA = \int_c^d \int_{h_1(y)}^{h_2(y)} f(x, y) \, dx \, dy. $$

Para poner los límites:
1.  Dibujar $D$, marcando las curvas que la limitan y sus intersecciones.
2.  Trazar un corte: vertical si se integra primero en $y$, horizontal si se integra primero en $x$.
3.  Leer los límites de adentro en el corte: por qué curva entra a $D$ y por cuál sale. Pueden depender de la otra variable.
4.  Leer los límites de afuera: el rango que recorren los cortes. Siempre son números.

**Nota**
Si los cortes en una dirección entran (o salen) por curvas distintas en distintas partes de $D$, hay que dividir $D$ en trozos y sumar, o usar cortes en la otra dirección.

**Nota**
Para verificar los límites: con $f = 1$, la integral debe dar el área de $D$.

## Cambio de orden de integración

Para cambiar el orden de una integral iterada:
1.  Leer la región a partir de los límites y dibujarla.
2.  Describirla con cortes en la otra dirección.
3.  Escribir la nueva integral iterada y calcular.

El valor de la integral no cambia, pero un orden puede ser mucho más fácil: por ejemplo, si en un orden aparece $\int e^{x^2} \, dx$ (que no tiene primitiva elemental), en el otro puede aparecer un factor que permite una sustitución.

## Coordenadas polares

Un punto $(x, y)$ del plano se describe con su distancia al origen $r \ge 0$ y el ángulo $\theta$ que forma con el eje $x$ positivo:
$$ x = r \cos \theta, \quad y = r \sin \theta, \quad x^2 + y^2 = r^2. $$

**Teorema**
Si $D = \{\alpha \le \theta \le \beta, h_1(\theta) \le r \le h_2(\theta)\}$ y $f$ es continua en $D$, entonces
$$ \iint_D f \, dA = \int_\alpha^\beta \int_{h_1(\theta)}^{h_2(\theta)} f(r \cos \theta, r \sin \theta) \, r \, dr \, d\theta. $$

**Nota**
¡No olvidar el factor $r$! Es decir, $dA = dx \, dy = r \, dr \, d\theta$. Un «rectángulo polar» pequeño tiene lados $\Delta r$ (en la dirección radial) y $r\Delta\theta$ (un arco de circunferencia), por lo que su área es aproximadamente $r\Delta r \Delta\theta$.

Conviene usar polares cuando la región está limitada por circunferencias centradas en el origen o por rectas que pasan por él, o cuando el integrando depende de $x^2 + y^2$. Algunas regiones típicas ($a > 0$):

| Región                                  | En polares                      |
| :-------------------------------------- | :------------------------------ |
| disco $x^2 + y^2 \le a^2$               | $0 \le r \le a, 0 \le \theta \le 2\pi$ |
| anillo $a^2 \le x^2 + y^2 \le b^2$      | $a \le r \le b, 0 \le \theta \le 2\pi$ |
| semidisco $x^2 + y^2 \le a^2, y \ge 0$  | $0 \le r \le a, 0 \le \theta \le \pi$  |
| cuarto de disco $x^2 + y^2 \le a^2, x, y \ge 0$ | $0 \le r \le a, 0 \le \theta \le \pi/2$ |

## Coordenadas cilíndricas (para el propuesto)

Si $E \subset \mathbb{R}^3$ es un sólido y $f: \mathbb{R}^3 \to \mathbb{R}$, la integral triple $\iiint_E f \, dV$ es la suma de densidades locales $\times$ volumen local sobre $E$. Con $f = 1$ se obtiene el volumen de $E$, y si $f$ es una densidad de masa, la masa de $E$. Fubini funciona igual que en dos variables: si $E = \{(x,y) \in D, u_1(x, y) \le z \le u_2(x, y)\}$, entonces
$$ \iiint_E f \, dV = \iint_D \left( \int_{u_1(x,y)}^{u_2(x,y)} f(x,y,z) \, dz \right) \, dA. $$
Las **coordenadas cilíndricas** son polares en el plano $xy$, dejando $z$ igual:
$$ x = r \cos \theta, \quad y = r \sin \theta, \quad z = z. $$
**Cambio de diferenciales**. En cartesianas $dV = dx \, dy \, dz$. Al pasar a cilíndricas, el factor $dx \, dy$ es el $dA$ del plano $xy$, que en polares es $r \, dr \, d\theta$, y $dz$ no cambia:
$$ dV = \underbrace{dx \, dy}_{r \, dr \, d\theta} \, dz = r \, dz \, dr \, d\theta. $$
Así, si $E = \{\alpha \le \theta \le \beta, h_1(\theta) \le r \le h_2(\theta), u_1 \le z \le u_2\}$, donde $u_1, u_2$ pueden depender de $r$ y $\theta$,
$$ \iiint_E f \, dV = \int_\alpha^\beta \int_{h_1(\theta)}^{h_2(\theta)} \int_{u_1}^{u_2} f(r \cos \theta, r \sin \theta, z) \, r \, dz \, dr \, d\theta. $$

**Nota**
Conviene usar cilíndricas cuando $E$ es simétrico alrededor del eje $z$: cilindros $x^2 + y^2 = a^2$ (es decir, $r = a$), paraboloides $z = x^2 + y^2$ (es decir, $z = r^2$) o conos $z = \sqrt{x^2 + y^2}$ (es decir, $z = r$).

# II. Ejercicios

## Problema 1

(a) Calcule $\iint_D y \, dA$, donde $D$ es la región encerrada por la parábola $x = y^2$ y la recta $y = x - 2$. Dibuje $D$ y describa sus límites. ¿Por qué conviene integrar primero en $x$? Escriba también la integral con cortes verticales (no es necesario calcularla).

(b) Un punto aleatorio $(X, Y)$ tiene densidad
$$ p(x, y) = \begin{cases} C(x + y) & \text{si } (x, y) \in T \\ 0 & \text{si no} \end{cases} \quad \text{donde } T = \{x \ge 0, y \ge 0, x + y \le 1\}. $$
Dibuje $T$ y describa sus límites. Encuentre $C$, la densidad marginal $p_X$ y $P(X < 1/2)$.

### Solución

(a) **Dibujo.** La recta es $x = y + 2$. Se corta con la parábola cuando $y^2 = y + 2$, es decir, $(y - 2)(y + 1) = 0$: en $y = -1$ y en $y = 2$ (puntos $(1, -1)$ y $(4, 2)$).

```
      y
      ^
      |
    4 + . (4,2)
      |   /
      |  /
      | / x = y²
      |/
    2 + .
      |  \
      |   \
      |    \ y = x - 2
      |     \
      +-------+------> x
    -1+ . (1,-1)
      |
```

**Límites (cortes horizontales).** Un corte horizontal en $y \in [-1, 2]$ entra a $D$ por la parábola $x = y^2$ y sale por la recta $x = y + 2$:
$$ D = \{-1 \le y \le 2, y^2 \le x \le y + 2\}. $$

**Cálculo.**
$$ \iint_D y \, dA = \int_{-1}^2 \int_{y^2}^{y+2} y \, dx \, dy = \int_{-1}^2 y(y + 2 - y^2) \, dy = \int_{-1}^2 (y^2 + 2y - y^3) \, dy $$
$$ = \left[ \frac{y^3}{3} + y^2 - \frac{y^4}{4} \right]_{-1}^2 = \left( \frac{8}{3} + 4 - 4 \right) - \left( -\frac{1}{3} + 1 - \frac{1}{4} \right) = \frac{8}{3} - \frac{5}{12} = \frac{9}{4}. $$

**¿Por qué no cortes verticales?** Un corte vertical siempre sale por la rama de arriba $y = \sqrt{x}$, pero **entra por curvas distintas**: si $0 \le x \le 1$ entra por la rama de abajo $y = -\sqrt{x}$, y si $1 \le x \le 4$ entra por la recta $y = x - 2$ (el cambio ocurre en la línea punteada $x = 1$). Hay que dividir $D$ en dos trozos:
$$ \iint_D y \, dA = \int_0^1 \int_{-\sqrt{x}}^{\sqrt{x}} y \, dy \, dx + \int_1^4 \int_{x-2}^{\sqrt{x}} y \, dy \, dx. $$
Se obtiene el mismo $9/4$ (la primera integral vale $0$ por simetría y la segunda vale $9/4$), pero hay que calcular dos integrales en vez de una.

(b) **Región.** $T$ es el triángulo de vértices $(0, 0)$, $(1, 0)$ y $(0, 1)$. Un corte vertical en $x \in [0, 1]$ va desde $y = 0$ hasta la recta $y = 1 - x$:
$$ T = \{0 \le x \le 1, 0 \le y \le 1 - x\}. $$

```
      y
      ^
    1 + .
      |  /|
      | / |
      |/  | x + y = 1
      +---+------> x
    0   1-x 1
```

**Constante $C$.** Con $x$ fijo,
$$ \int_0^{1-x} (x + y) \, dy = \left[ xy + \frac{y^2}{2} \right]_0^{1-x} = x(1-x) + \frac{(1-x)^2}{2} = \frac{(1-x)(2x + 1-x)}{2} = \frac{(1-x)(1+x)}{2} = \frac{1-x^2}{2}. $$
Luego
$$ \iint_T (x + y) \, dA = \int_0^1 \frac{1-x^2}{2} \, dx = \frac{1}{2} \left[ x - \frac{x^3}{3} \right]_0^1 = \frac{1}{2} \left( 1 - \frac{1}{3} \right) = \frac{1}{3}. $$
Como $p > 0$ (con $C > 0$) y $p = 0$ fuera de $T$, la condición $\iint_{\mathbb{R}^2} p \, dA = 1$ es $C \cdot 1/3 = 1$, es decir, $C = 3$.

**Marginal.** Para obtener $p_X$ integramos la variable que no nos interesa. Si $0 \le x \le 1$, el corte vertical de $T$ va de $y = 0$ a $y = 1 - x$, y esa integral ya la hicimos:
$$ p_X(x) = \int_{-\infty}^\infty p(x, y) \, dy = 3 \int_0^{1-x} (x + y) \, dy = 3 \frac{1-x^2}{2}. $$
y $p_X(x) = 0$ si $x \notin [0, 1]$. Verificación: $\int_0^1 3 \frac{1-x^2}{2} \, dx = 3 \cdot \frac{1}{3} = 1$.

**Probabilidad.**
$$ P\left(X < \frac{1}{2}\right) = \int_0^{1/2} 3 \frac{1-x^2}{2} \, dx = \frac{3}{2} \left[ x - \frac{x^3}{3} \right]_0^{1/2} = \frac{3}{2} \left( \frac{1}{2} - \frac{1}{24} \right) = \frac{3}{2} \frac{11}{24} = \frac{11}{16} \approx 0.69. $$
Con una densidad uniforme en $T$, el resultado sería la fracción del área de $T$ con $x < 1/2$, que es $(1/2 - 1/8)/(1/2) = 3/4$. Nuestra densidad da menos, porque $p = 3(x + y)$ crece al alejarse del origen, y el trozo de $T$ con $x > 1/2$ (un triángulo pequeño donde $x + y \ge 1/2$) está lejos del origen.

## Problema 2

Dibuje la región de integración, cambie el orden de integración y calcule.

(a) $\int_0^4 \int_{\sqrt{y}}^2 \sqrt{x^3 + 1} \, dx \, dy$.

(b) Escriba como una sola integral iterada y calcule:
$$ \int_0^1 \int_0^x e^x \, dy \, dx + \int_1^2 \int_0^{2-x} e^x \, dy \, dx. $$

### Solución

En las figuras, el corte gris corresponde al orden original y el corte rosado al nuevo orden.

(a) **Región.** Los límites dicen $0 \le y \le 4$ y $\sqrt{y} \le x \le 2$: cortes horizontales que entran por la curva $x = \sqrt{y}$ (es decir, $y = x^2$ con $x \ge 0$) y salen por la recta $x = 2$. La región está bajo la parábola $y = x^2$ y sobre el eje $x$, con $0 \le x \le 2$.

```
      y
      ^
    4 + .
      |  /|
      | / |
      |/  | y = x²
    2 +   |
      |   |
      |   |
      +---+------> x
    0   2   x = 2
```

**Cambio de orden.** Un corte vertical en $x \in [0, 2]$ va desde $y = 0$ hasta $y = x^2$:
$$ \int_0^4 \int_{\sqrt{y}}^2 \sqrt{x^3 + 1} \, dx \, dy = \int_0^2 \int_0^{x^2} \sqrt{x^3 + 1} \, dy \, dx = \int_0^2 x^2 \sqrt{x^3 + 1} \, dx. $$
Con $u = x^3 + 1$, $du = 3x^2 \, dx$:
$$ \int_0^2 x^2 \sqrt{x^3 + 1} \, dx = \frac{1}{3} \int_1^9 \sqrt{u} \, du = \frac{1}{3} \left[ \frac{2}{3} u^{3/2} \right]_1^9 = \frac{2}{9} (9^{3/2} - 1^{3/2}) = \frac{2}{9} (27 - 1) = \frac{52}{9} \approx 5.78. $$
En el orden original, la integral de adentro $\int \sqrt{x^3 + 1} \, dx$ no tiene primitiva elemental. Al cambiar el orden aparece el factor $x^2$ (el largo del corte vertical), que es justo lo que necesita la sustitución.

(b) **Región.** La primera integral recorre el triángulo $0 \le x \le 1, 0 \le y \le x$, y la segunda el triángulo $1 \le x \le 2, 0 \le y \le 2 - x$. Juntos forman el triángulo de vértices $(0,0)$, $(2,0)$ y $(1,1)$. Con cortes verticales hubo que dividirlo en dos porque el «techo» cambia en $x = 1$: antes es la recta $y = x$ y después la recta $y = 2 - x$ (como en el Problema 1(a), donde los cortes verticales entraban por curvas distintas).

```
      y
      ^
    1 + . (1,1)
      |  / \
      | /   \
      |/     \
      +-------+------> x
    0   1   2
      y = x   y = 2 - x
```

**Cambio de orden.** Un corte horizontal en $y \in [0, 1]$ entra por la recta $y = x$ (es decir, $x = y$) y sale por la recta $y = 2 - x$ (es decir, $x = 2 - y$). Queda una sola integral:
$$ \int_0^1 \int_y^{2-y} e^x \, dx \, dy = \int_0^1 (e^{2-y} - e^y) \, dy = \left[ -e^{2-y} - e^y \right]_0^1 $$
$$ = (-e - e) - (-e^2 - 1) = e^2 - 2e + 1 = (e - 1)^2 \approx 2.95. $$

**Verificación** en el orden original, donde cada trozo necesita integración por partes:
$$ \int_0^1 x e^x \, dx = \left[ (x - 1)e^x \right]_0^1 = 1, \quad \int_1^2 (2 - x)e^x \, dx = \left[ (3 - x)e^x \right]_1^2 = e^2 - 2e, $$
y efectivamente $1 + e^2 - 2e = (e - 1)^2$.

## Problema 3

(a) Calcule, pasando a coordenadas polares,
$$ \int_0^1 \int_0^{\sqrt{1-x^2}} e^{x^2+y^2} \, dy \, dx. $$
¿Por qué no se puede calcular directamente en cartesianas?

(b) El error de posición de un GPS (en metros) es un punto aleatorio $(X, Y)$ con densidad
$$ p(x, y) = C e^{-(x^2+y^2)/2}, \quad (x, y) \in \mathbb{R}^2, $$
llamada **densidad normal estándar** en dos variables. Para $R > 0$, sea $D_R$ el disco de radio $R$ centrado en el origen. Calcule $\iint_{D_R} e^{-(x^2+y^2)/2} \, dA$ y, haciendo $R \to \infty$, encuentre $C$. Luego calcule la probabilidad de que el error sea de a lo más $R$ metros, $P(X^2 + Y^2 < R^2)$, y el radio $R$ que contiene el 95% de los errores.

### Solución

(a) **Región.** Los límites dicen $0 \le x \le 1$ y $0 \le y \le \sqrt{1 - x^2}$: los cortes verticales van desde el eje $x$ hasta la circunferencia $x^2 + y^2 = 1$. Es el cuarto de disco del primer cuadrante: $0 \le \theta \le \pi/2, 0 \le r \le 1$.

```
      y
      ^
    1 + .
      |  /
      | / x² + y² = 1
      |/
      +-------+------> x
    0   1
```

Como $x^2 + y^2 = r^2$ y $dA = r \, dr \, d\theta$:
$$ \int_0^1 \int_0^{\sqrt{1-x^2}} e^{x^2+y^2} \, dy \, dx = \int_0^{\pi/2} \int_0^1 e^{r^2} \, r \, dr \, d\theta = \int_0^{\pi/2} \left[ \frac{1}{2} e^{r^2} \right]_0^1 \, d\theta = \int_0^{\pi/2} \frac{1}{2} (e - 1) \, d\theta = \frac{\pi}{4} (e - 1) \approx 1.35. $$
En cartesianas, la integral de adentro es $e^{x^2} \int e^{y^2} \, dy$, y $e^{y^2}$ no tiene primitiva elemental. En polares, el factor $r$ de $dA$ es justo lo que necesita la sustitución $u = r^2$.

(b) **Integral en el disco.** En polares, $D_R = \{0 \le \theta \le 2\pi, 0 \le r \le R\}$ y $e^{-(x^2+y^2)/2} = e^{-r^2/2}$. Como en (a), el factor $r$ permite la sustitución:
$$ \iint_{D_R} e^{-(x^2+y^2)/2} \, dA = \int_0^{2\pi} \int_0^R e^{-r^2/2} \, r \, dr \, d\theta = \int_0^{2\pi} \left[ -e^{-r^2/2} \right]_0^R \, d\theta = \int_0^{2\pi} (1 - e^{-R^2/2}) \, d\theta = 2\pi (1 - e^{-R^2/2}). $$

**Constante $C$.** Cuando $R \to \infty$ se tiene $e^{-R^2/2} \to 0$, así que
$$ \iint_{\mathbb{R}^2} e^{-(x^2+y^2)/2} \, dA = \lim_{R \to \infty} 2\pi (1 - e^{-R^2/2}) = 2\pi. $$
Como $p > 0$, la condición $\iint_{\mathbb{R}^2} p \, dA = 1$ da $C \cdot 2\pi = 1$, es decir, $C = 1/(2\pi)$:
$$ p(x, y) = \frac{1}{2\pi} e^{-(x^2+y^2)/2}. $$

**Probabilidad.** El evento «el error es de a lo más $R$ metros» es $(X, Y) \in D_R$, así que
$$ P(X^2 + Y^2 < R^2) = \iint_{D_R} \frac{1}{2\pi} e^{-(x^2+y^2)/2} \, dA = 1 - e^{-R^2/2}. $$
Por ejemplo, con $R = 1$ la probabilidad es $1 - e^{-1/2} \approx 0.39$, y con $R = 2$ es $1 - e^{-2} \approx 0.86$.

**Radio del 95%.**
$$ 1 - e^{-R^2/2} = 0.95 \iff e^{-R^2/2} = \frac{1}{20} \iff \frac{R^2}{2} = \ln 20 \iff R = \sqrt{2 \ln 20} \approx 2.45. $$

**Observación 1.** El valor $1.96$, que da $95\%$ para la normal de una variable, aquí solo da $1 - e^{-1.96^2/2} \approx 0.85$. En dos dimensiones el error tiene que ser pequeño **en ambas coordenadas a la vez**, así que se necesita un radio mayor.

**Observación 2 (la constante de la normal).** Como $e^{-(x^2+y^2)/2} = e^{-x^2/2} e^{-y^2/2}$, en los cuadrados $[-R, R]^2$ la integral se separa. Esos cuadrados quedan entre los discos $D_R$ y $D_{R\sqrt{2}}$, así que en el límite dan lo mismo:
$$ \left( \int_{-\infty}^\infty e^{-x^2/2} \, dx \right)^2 = 2\pi \implies \int_{-\infty}^\infty e^{-x^2/2} \, dx = \sqrt{2\pi}. $$
Por eso la densidad normal estándar de una variable es $\frac{1}{\sqrt{2\pi}} e^{-x^2/2}$. La función $e^{-x^2/2}$ no tiene primitiva elemental, pero pasando a dos variables y a polares la integral sí se puede calcular.

## Problema 4 (Propuesto)

Este problema usa coordenadas polares en regiones menos directas.

(a) Sea $D$ la región que está dentro de la circunferencia $x^2 + y^2 = 2x$ y fuera de la circunferencia $x^2 + y^2 = 1$. Muestre que, en polares, la circunferencia $x^2 + y^2 = 2x$ es $r = 2 \cos \theta$, con $\theta \in [-\pi/2, \pi/2]$. Luego encuentre los ángulos donde se cortan ambas circunferencias, describa $D$ en polares y calcule su área.

(b) Con la densidad normal $p$ del Problema 3(b), calcule la distancia promedio al origen,
$$ \iint_{\mathbb{R}^2} \sqrt{x^2 + y^2} \, p(x, y) \, dA. $$
**Indicación:** integre por partes y use que $\int_{-\infty}^\infty e^{-t^2/2} \, dt = \sqrt{2\pi}$. ¿Cuánto vale $P(Y > |X|)$? Responda sin integrar.

## Problema 5 (Propuesto)

Este problema usa coordenadas cilíndricas (ver la última sección del Resumen).

Un recipiente tiene la forma del sólido $E$ limitado por el paraboloide $z = x^2 + y^2$ y el plano $z = 4$.

(a) Describa $E$ en coordenadas cilíndricas y calcule su volumen.

(b) Si el recipiente se llena hasta una altura $h$, con $0 < h < 4$, calcule el volumen de líquido $V(h)$. ¿Hasta qué altura hay que llenarlo para que contenga la mitad de su capacidad? ¿Por qué no es $h = 2$?
