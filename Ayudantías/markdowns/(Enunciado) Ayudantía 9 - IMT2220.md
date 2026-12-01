Cálculo para Ciencia de Datos
(IMT2220)
Ayudantía 9

Ayudantía 9
Kevin Cardemil
kevin.cardemil@uc.cl

I. Resumen de Contenido

### Regiones que dependen de la otra variable
Cuando la región D no es un rectángulo, los límites de la integral de adentro dependen de la otra variable.
*   Tipo I (cortes verticales): si $D = \{a \leq x \leq b, g_1(x) \leq y \leq g_2(x)\}$, entonces
    $$\iint_D f \, dA = \int_a^b \int_{g_1(x)}^{g_2(x)} f(x, y) \, dy \, dx.$$
*   Tipo II (cortes horizontales): si $D = \{c \leq y \leq d, h_1(y) \leq x \leq h_2(y)\}$, entonces
    $$\iint_D f \, dA = \int_c^d \int_{h_1(y)}^{h_2(y)} f(x, y) \, dx \, dy.$$

#### Para poner los límites:
1.  Dibujar **D**, marcando las curvas que la limitan y sus intersecciones.
2.  Trazar un corte: vertical si se integra primero en y, horizontal si se integra primero en x.
3.  Leer los límites de adentro en el corte: por qué curva entra a **D** y por cuál sale. **Pueden depender de la otra variable.**
4.  Leer los límites de afuera: el rango que recorren los cortes. **Siempre son números.**

**Nota**
Si los cortes en una dirección entran (o salen) por curvas distintas en distintas partes de D, hay que dividir D en trozos y sumar, o usar cortes en la otra dirección.

**Nota**
Para verificar los límites: con $f = 1$, la integral debe dar el área de D.

### Cambio de orden de integración
Para cambiar el orden de una integral iterada:
1.  Leer la región a partir de los límites y dibujarla.
2.  Describirla con cortes en la otra dirección.
3.  Escribir la nueva integral iterada y calcular.
El valor de la integral no cambia, pero un orden puede ser mucho más fácil: por ejemplo, si en un orden aparece $\int e^{x^2} dx$ (que no tiene primitiva elemental), en el otro puede aparecer un factor que permite una sustitución.

### Coordenadas polares
Un punto $(x, y)$ del plano se describe con su distancia al origen $r \geq 0$ y el ángulo $\theta$ que forma con el eje x positivo:
$$x = r \cos \theta, \quad y = r \sin \theta, \quad x^2 + y^2 = r^2.$$

**Teorema**
Si $D = \{\alpha \leq \theta \leq \beta, h_1(\theta) \leq r \leq h_2(\theta)\}$ y $f$ es continua en D, entonces
$$\iint_D f \, dA = \int_\alpha^\beta \int_{h_1(\theta)}^{h_2(\theta)} f(r \cos \theta, r \sin \theta) r \, dr \, d\theta.$$

**Nota**
¡No olvidar el factor r! Es decir, $dA = dx \, dy = r \, dr \, d\theta$. Un «rectángulo polar» pequeño tiene lados $\Delta r$ (en la dirección radial) y $r\Delta\theta$ (un arco de circunferencia), por lo que su área es aproximadamente $r\Delta r \Delta\theta$.
Conviene usar polares cuando la región está limitada por circunferencias centradas en el origen o por rectas que pasan por él, o cuando el integrando depende de $x^2 + y^2$. Algunas regiones típicas ($a > 0$):

| Región | En polares |
| :---------------------- | :---------------------- |
| disco $x^2 + y^2 \leq a^2$ | $0 \leq r \leq a, 0 \leq \theta \leq 2\pi$ |
| anillo $a^2 \leq x^2 + y^2 \leq b^2$ | $a \leq r \leq b, 0 \leq \theta \leq 2\pi$ |
| semidisco $x^2 + y^2 \leq a^2, y \geq 0$ | $0 \leq r \leq a, 0 \leq \theta \leq \pi$ |
| cuarto de disco $x^2 + y^2 \leq a^2, x,y \geq 0$ | $0 \leq r \leq a, 0 \leq \theta \leq \pi/2$ |

### Coordenadas cilíndricas (para el propuesto)
Si $E \subset \mathbb{R}^3$ es un sólido y $f: \mathbb{R}^3 \to \mathbb{R}$, la integral triple $\iiint_E f \, dV$ es la suma de densidades locales $\times$ volumen local sobre $E$. Con $f = 1$ se obtiene el volumen de $E$, y si $f$ es una densidad de masa, la masa de $E$. Fubini funciona igual que en dos variables: si $E = \{(x,y) \in D, u_1(x, y) \leq z \leq u_2(x, y)\}$, entonces
$$\iiint_E f \, dV = \iint_D \left( \int_{u_1(x,y)}^{u_2(x,y)} f(x,y,z) \, dz \right) dA.$$
Las **coordenadas cilíndricas** son polares en el plano xy, dejando z igual:
$$x = r \cos \theta, \quad y = r \sin \theta, \quad z = z.$$

#### Cambio de diferenciales.
En cartesianas $dV = dx \, dy \, dz$. Al pasar a cilíndricas, el factor $dx \, dy$ es el $dA$ del plano xy, que en polares es $r \, dr \, d\theta$, y $dz$ no cambia:
$$dV = \underbrace{dx \, dy}_{r \, dr \, d\theta} dz = r \, dz \, dr \, d\theta.$$
Así, si $E = \{\alpha \leq \theta \leq \beta, h_1(\theta) \leq r \leq h_2(\theta), u_1 \leq z \leq u_2\}$, donde $u_1, u_2$ pueden depender de $r$ y $\theta$,
$$\iiint_E f \, dV = \int_\alpha^\beta \int_{h_1(\theta)}^{h_2(\theta)} \int_{u_1}^{u_2} f(r \cos \theta, r \sin \theta, z) r \, dz \, dr \, d\theta.$$

**Nota**
Conviene usar cilíndricas cuando $E$ es simétrico alrededor del eje z: cilindros $x^2 + y^2 = a^2$ (es decir, $r = a$), paraboloides $z = x^2 + y^2$ (es decir, $z = r^2$) o conos $z = \sqrt{x^2 + y^2}$ (es decir, $z = r$).

II. Ejercicios

### Problema 1
(a) Calcule $\iint_D y \, dA$, donde $D$ es la región encerrada por la parábola $x = y^2$ y la recta $y = x - 2$. Dibuje $D$ y describa sus límites. ¿Por qué conviene integrar primero en x? Escriba también la integral con cortes verticales (no es necesario calcularla).
(b) Un punto aleatorio $(X, Y)$ tiene densidad
$$p(x, y) = \begin{cases} C(x + y) & \text{si } (x, y) \in T \\ 0 & \text{si no} \end{cases} \quad \text{donde } T = \{x \geq 0, y \geq 0, x + y \leq 1\}.$$
Dibuje $T$ y describa sus límites. Encuentre $C$, la densidad marginal $p_X$ y $P(X < 1/2)$.

### Problema 2
Dibuje la región de integración, cambie el orden de integración y calcule.
(a)
$$\int_0^2 \int_{\sqrt{y}}^2 \sqrt{x^3 + 1} \, dx \, dy.$$
(b) Escriba como una sola integral iterada y calcule:
$$\int_0^1 \int_0^{2-x} e^{x^2} \, dy \, dx + \int_1^2 \int_0^{2-x} e^{x^2} \, dy \, dx.$$

### Problema 3
(a) Calcule, pasando a coordenadas polares,
$$\int_0^1 \int_0^{\sqrt{1-x^2}} e^{x^2+y^2} \, dy \, dx.$$
¿Por qué no se puede calcular directamente en cartesianas?
(b) El error de posición de un GPS (en metros) es un punto aleatorio $(X, Y)$ con densidad
$$p(x,y) = Ce^{-(x^2+y^2)/2}, \quad (x, y) \in \mathbb{R}^2,$$
llamada **densidad normal estándar** en dos variables. Para $R > 0$, sea $D_R$ el disco de radio $R$ centrado en el origen. Calcule $\iint_{D_R} e^{-(x^2+y^2)/2} \, dA$ y, haciendo $R \to \infty$, encuentre $C$. Luego calcule la probabilidad de que el error sea de a lo más $R$ metros, $P(X^2 + Y^2 < R^2)$, y el radio $R$ que contiene el 95% de los errores.

### Problema 4 (Propuesto)
Este problema usa coordenadas polares en regiones menos directas.
(a) Sea $D$ la región que está dentro de la circunferencia $x^2 + y^2 = 2x$ y fuera de la circunferencia $x^2 + y^2 = 1$. Muestre que, en polares, la circunferencia $x^2 + y^2 = 2x$ es $r = 2 \cos \theta$, con $\theta \in [-\pi/2, \pi/2]$. Luego encuentre los ángulos donde se cortan ambas circunferencias, describa $D$ en polares y calcule su área.
(b) Con la densidad normal $p$ del Problema 3(b), calcule la distancia promedio al origen,
$$\iint_{\mathbb{R}^2} \sqrt{x^2 + y^2} \, p(x, y) \, dA.$$
Indicación: integre por partes y use que $\int_{-\infty}^\infty e^{-t^2/2} \, dt = \sqrt{2\pi}$. ¿Cuánto vale $P(Y > |X|)$? Responda sin integrar.

### Problema 5 (Propuesto)
Este problema usa coordenadas cilíndricas (ver la última sección del Resumen).
Un recipiente tiene la forma del sólido $E$ limitado por el paraboloide $z = x^2 + y^2$ y el plano $z = 4$.
(a) Describa $E$ en coordenadas cilíndricas y calcule su volumen.
(b) Si el recipiente se llena hasta una altura $h$, con $0 < h < 4$, calcule el volumen de líquido $V(h)$. ¿Hasta qué altura hay que llenarlo para que contenga la mitad de su capacidad? ¿Por qué no es $h = 2$?
