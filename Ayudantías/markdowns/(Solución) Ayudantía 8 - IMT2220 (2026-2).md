Cálculo para Ciencia de Datos
(IMT2220)

Ayudantía 8

Kevin Cardemil
kevin.cardemil@uc.cl

# I. Resumen de Contenido

## La integral doble

Si $f : \mathbb{R}^2 \to \mathbb{R}$ es continua en un rectángulo $R = [a, b] \times [c, d]$, la integral doble $\iint_R f \, dA$ es la suma de densidades locales $\times$ área local sobre $R$.

**Nota**
Pueden pensar que la integral doble $\iint_R f \, dA$ consiste en calcular el «volumen»: una base $R$ por una altura $f$ (es decir, base $\times$ altura).

Según qué represente $f$, la integral es:

| Si $f$ es...                  | $\iint_R f \, dA$ es...                               |
| :---------------------------- | :---------------------------------------------------- |
| la altura de un cuerpo        | el volumen del cuerpo                                 |
| una densidad de masa          | la masa de una lámina plana                           |
| (e.g. p en dos dimensiones [kg/m²]) | (de dos dimensiones)                                  |
| una densidad de probabilidad  | la probabilidad del evento $R$                       |

## Teorema de Fubini

Si $f: \mathbb{R}^2 \to \mathbb{R}$ es continua en $R = [a, b] \times [c, d]$, la integral doble se calcula como dos integrales de una variable, en cualquier orden:

$$\iint_R f \, dA = \int_c^d \int_a^b f(x, y) \, dy \, dx = \int_a^b \int_c^d f(x, y) \, dx \, dy.$$

En la integral de adentro, la otra variable se trata como constante.

**Nota**
Aunque ambos órdenes dan lo mismo, uno puede ser mucho más fácil. Si en un orden aparece una integración por partes difícil (o imposible), pruebe el otro.

**Nota**
Si $f(x, y) = g(x)h(y)$, la integral se separa:

$$\iint_R g(x)h(y) \, dA = \left( \int_a^b g(x) \, dx \right) \left( \int_c^d h(y) \, dy \right).$$

## Densidad conjunta

### Definición

$p : \mathbb{R}^2 \to \mathbb{R}$ es una densidad conjunta si $p(x, y) \ge 0$ y $\iint_{\mathbb{R}^2} p \, dA = 1$.

Si el punto aleatorio $(X, Y)$ tiene densidad $p$, entonces

$$P((X,Y) \in D) = \iint_D p \, dA$$

para cualquier región $D \subset \mathbb{R}^2$.

Cálculo para Ciencia de Datos
(IMT2220)

Ayudantía 8

**Ejemplo**
Si $D = [a, b] \times [c, d]$ la integral se convierte en lo que ya conocemos: $P((X,Y) \in D) = \int_a^b \int_c^d p(x, y) \, dy \, dx$.

## Regiones no rectangulares (para el propuesto)

*   **Tipo I** (cortes verticales): si $D = \{a \le x \le b, g_1(x) \le y \le g_2(x)\}$, entonces

    $$\iint_D f \, dA = \int_a^b \int_{g_1(x)}^{g_2(x)} f(x, y) \, dy \, dx.$$

*   **Tipo II** (cortes horizontales): si $D = \{c \le y \le d, h_1(y) \le x \le h_2(y)\}$, entonces

    $$\iint_D f \, dA = \int_c^d \int_{h_1(y)}^{h_2(y)} f(x, y) \, dx \, dy.$$

Para cambiar el orden: dibujar la región a partir de los límites, trazar un corte en la otra dirección, leer los límites de adentro (pueden depender de la otra variable) y luego los de afuera, que siempre **son números**.

Cálculo para Ciencia de Datos
(IMT2220)

Ayudantía 8

# II. Ejercicios

## Problema 1

Calcule las siguientes integrales dobles.

(a) $\iint_R (x + 2y) \, dA$, con $R = [0, 2] \times [0, 1]$. Hágalo en los dos órdenes y compruebe que obtiene lo mismo.
(b) $\iint_R e^{x+y} \, dA$, con $R = [0, 1] \times [0, 1]$.
(c) $\iint_R \sin(x + y) \, dA$, con $R = [0, \pi/2] \times [0, \pi/2]$.

### Solución

(a) Primero en y, luego en x. Con x fijo, x es una constante:

$$\int_0^1 (x + 2y) \, dy = [xy + y^2]_0^1 = x + 1.$$

Luego

$$\iint_R (x + 2y) \, dA = \int_0^2 (x + 1) \, dx = \left[ \frac{x^2}{2} + x \right]_0^2 = 2 + 2 = 4.$$

Primero en x, luego en y. Ahora y es la constante:

$$\int_0^2 (x + 2y) \, dx = \left[ \frac{x^2}{2} + 2yx \right]_0^2 = 2 + 4y.$$

y

$$\iint_R (x + 2y) \, dA = \int_0^1 (2 + 4y) \, dy = [2y + 2y^2]_0^1 = 2 + 2 = 4.$$

Ambos órdenes dan 4, como asegura el Teorema de Fubini.

(b) Como $e^{x+y} = e^x e^y$, la integral se separa:

$$\iint_R e^{x+y} \, dA = \left( \int_0^1 e^x \, dx \right) \left( \int_0^1 e^y \, dy \right) = (e-1)(e-1) = (e-1)^2 \approx 2.95.$$

Si no se dan cuenta de que se separa, Fubini lleva al mismo lugar: $\int_0^1 e^{x+y} \, dy = e^x (e - 1)$, y luego $\int_0^1 e^x (e - 1) \, dx = (e - 1)^2$.

(c) Integramos primero en y, con x fijo. Una primitiva de $\sin(x + y)$ en y es $-\cos(x + y):$

$$\int_0^{\pi/2} \sin(x + y) \, dy = [-\cos(x + y)]_0^{\pi/2} = -\cos(x + \pi/2) + \cos x = \sin x + \cos x,$$

donde usamos que $\cos(x + \pi/2) = -\sin x$. Luego

$$\iint_R \sin(x + y) \, dA = \int_0^{\pi/2} (\sin x + \cos x) \, dx$$
$$= [-\cos x + \sin x]_0^{\pi/2} = (0 + 1) - (-1 + 0) = 2.$$

Otra forma: $\sin(x + y)$ no se separa, pero $\sin(x + y) = \sin x \cos y + \cos x \sin y$ es una suma de dos funciones que sí se separan. Como $\int_0^{\pi/2} \sin t \, dt = \int_0^{\pi/2} \cos t \, dt = 1$, la integral es $1 \cdot 1 + 1 \cdot 1 = 2$.

Cálculo para Ciencia de Datos
(IMT2220)

Ayudantía 8

## Problema 2

(a) Calcule $\iint_R y e^{xy} \, dA$, con $R = [0, 1] \times [0, 2]$. ¿Qué orden de integración conviene? ¿Qué pasa si intenta el otro?
(b) Calcule $\iint_R \frac{x}{1+xy} \, dA$, con $R = [0, 1] \times [0, 1]$.
(c) Calcule el volumen del sólido que está bajo el paraboloide $z = 4 - x^2 - 2y^2$ y sobre el cuadrado $[0, 1] \times [0, 1]$ del plano $xy$. Haga un bosquejo del sólido.

### Solución

(a) Conviene integrar primero en x. Con y fijo, la derivada de $e^{xy}$ respecto a x es $y e^{xy}$, que es justo lo que queremos integrar:

$$\int_0^1 y e^{xy} \, dx = [e^{xy}]_0^1 = e^y - 1.$$

Luego

$$\iint_R y e^{xy} \, dA = \int_0^2 (e^y - 1) \, dy = [e^y - y]_0^2 = (e^2 - 2) - 1 = e^2 - 3 \approx 4.39.$$

En el otro orden, con x fijo hay que calcular $\int_0^2 y e^{xy} \, dy$ por partes ($u = y, dv = e^{xy} \, dy, v = e^{xy}/x$, para $x \ne 0$):

$$\int_0^2 y e^{xy} \, dy = \left[ y \frac{e^{xy}}{x} \right]_0^2 - \int_0^2 \frac{e^{xy}}{x} \, dy = \frac{2e^{2x}}{x} - \frac{e^{2x} - 1}{x^2}.$$

Ahora hay que integrar esto en $x \in [0, 1]$, y cada término por separado explota en $x = 0$. Se puede terminar notando que la expresión es exactamente la derivada de $(e^{2x} - 1)/x$, de modo que

$$\int_0^1 \left( \frac{2e^{2x}}{x} - \frac{e^{2x} - 1}{x^2} \right) \, dx = \left[ \frac{e^{2x} - 1}{x} \right]_0^1 = (e^2 - 1) - \lim_{x \to 0} \frac{e^{2x} - 1}{x} = e^2 - 1 - 2 = e^2 - 3.$$

Llegamos a lo mismo, pero con mucho más trabajo (y un límite).

(b) Ahora conviene integrar primero en y. Con x fijo, la derivada de $\ln(1 + xy)$ respecto a y es $x/(1 + xy):$

$$\int_0^1 \frac{x}{1 + xy} \, dy = [\ln(1+xy)]_0^1 = \ln(1 + x).$$

Luego, con el cambio $u = 1 + x$ y la primitiva $\int \ln u \, du = u \ln u - u$,

$$\iint_R \frac{x}{1+xy} \, dA = \int_0^1 \ln(1+x) \, dx = \int_1^2 \ln u \, du$$
$$= [u \ln u - u]_1^2 = (2 \ln 2 - 2) - (0 - 1) = 2 \ln 2 - 1 \approx 0.386.$$

En el otro orden, la integral de adentro $\int_0^1 x/(1 + xy) \, dx$ obliga a separar la fracción y deja términos como $\ln(1+y)/y^2$, bastante más difíciles de integrar.

(c) Sea $f(x,y) = 4 - x^2 - 2y^2$. En el cuadrado $Q = [0, 1] \times [0, 1]$, el menor valor de $f$ se alcanza en $(1, 1)$ y es $f(1, 1) = 1 > 0$, así que el paraboloide está siempre sobre el plano $xy$ y el volumen es

$$V = \iint_Q (4 - x^2 - 2y^2) \, dA.$$

Con x fijo,

Cálculo para Ciencia de Datos
(IMT2220)

Ayudantía 8

$$\int_0^1 (4 - x^2 - 2y^2) \, dy = \left[ 4y - x^2y - \frac{2y^3}{3} \right]_0^1 = 4 - x^2 - \frac{2}{3} = \frac{10}{3} - x^2,$$

y entonces

$$V = \int_0^1 \left( \frac{10}{3} - x^2 \right) \, dx = \frac{10}{3} - \frac{1}{3} = 3.$$

Bosquejo. El paraboloide se abre hacia abajo con vértice en $(0, 0, 4)$. Sobre el cuadrado, la altura baja desde 4 en el origen hasta $f(1,0) = 3$, $f(0,1) = 2$ y $f(1, 1) = 1$: el techo del sólido es curvo y cae más rápido en la dirección y (por el $2y^2$).

```
      z
      ^
      |
      |   (0,0,4)
      |  /
      | /
      |/
      +---------------------> y
     /| (0,1,2)
    / |
   /  |
  /   |
 (1,0,3)
/     |
+------(1,1,1)
x
```

Cálculo para Ciencia de Datos
(IMT2220)

Ayudantía 8

## Problema 3

Una aplicación de delivery atiende una zona cuadrada de 1 km $\times$ 1 km, que representamos como $Q = [0, 1] \times [0, 1]$. El centro comercial está en la esquina $(1, 1)$, y por eso los pedidos tienden a concentrarse cerca de ella. Se propone modelar la ubicación $(X, Y)$ de un pedido con la densidad

$$p(x, y) = \begin{cases} C e^{x+y} & \text{si } (x, y) \in Q \\ 0 & \text{si no.} \end{cases}$$

(a) Usando el Problema 1, encuentre C para que p sea una densidad conjunta. ¿Puede p(x, y) ser mayor que 1? ¿Es eso un problema?
(b) Calcule la probabilidad de que un pedido caiga en el cuadrante $[0, 1/2] \times [0, 1/2]$, el más alejado del centro comercial. Compárela con la que daría un modelo uniforme en Q.
(c) Calcule $P(X \le 1/2)$, es decir, la probabilidad de que el pedido caiga en la mitad izquierda de la zona. ¿Qué relación observa entre su respuesta y la de (b)?
(d) La empresa quiere poner un repartidor fijo en el cuadrante $[1/2, 1] \times [1/2, 1]$. ¿Qué fracción de los pedidos caen ahí? ¿Y qué fracción cae fuera del cuadrante de (b)?

### Solución

En todo el problema usaremos que, como $e^{x+y} = e^x e^y$, para cualquier rectángulo $[a, b] \times [c, d] \subset Q$

$$\int_a^b \int_c^d e^{x+y} \, dy \, dx = \left( \int_a^b e^x \, dx \right) \left( \int_c^d e^y \, dy \right) = (e^b - e^a)(e^d - e^c).$$

También usaremos que $e - 1 = (\sqrt{e} - 1)(\sqrt{e} + 1)$ (suma por diferencia, con $e = (\sqrt{e})^2$).

(a) Como $C > 0$ y $e^{x+y} > 0$, se cumple $p \ge 0$. Como $p = 0$ fuera de $Q$, la condición $\iint_{\mathbb{R}^2} p \, dA = 1$ se reduce a una integral sobre $Q$, que calculamos en el Problema 1(b):

$$1 = \iint_Q C e^{x+y} \, dA = C(e-1)^2 \implies C = \frac{1}{(e-1)^2} \approx 0.339.$$

Sí, $p$ puede ser mayor que 1: por ejemplo, $p(1, 1) = e^2/(e-1)^2 \approx 2.50$. No es un problema, porque $p(x, y)$ no es una probabilidad, sino probabilidad por unidad de área. Las probabilidades son integrales de $p$, y esas sí quedan entre 0 y 1. Por ejemplo, un cuadradito de 100 m $\times$ 100 m (área $0.01 \text{km}^2$) junto al centro comercial tiene probabilidad aproximada $2.5 \cdot 0.01 = 0.025$.

(b)

$$P\left((X,Y) \in \left[0, \frac{1}{2}\right]^2\right) = C \left( \int_0^{1/2} e^x \, dx \right)^2 = \frac{(\sqrt{e}-1)^2}{(e-1)^2}$$
$$= \frac{(\sqrt{e}-1)^2}{(\sqrt{e}-1)^2 (\sqrt{e}+1)^2} = \frac{1}{(\sqrt{e}+1)^2} \approx 0.143.$$

Con un modelo uniforme en $Q$, la densidad sería constante e igual a $1/\text{Área}(Q) = 1$, y la probabilidad sería el área del cuadrante: $1/4 = 0.25$. Nuestro modelo le da menos probabilidad a la zona lejana al centro comercial (alrededor de un 14% de los pedidos en vez de un 25%), como esperábamos.

(c) Como $p = 0$ fuera de $Q$, el evento $X \le 1/2$ corresponde al rectángulo $[0, 1/2] \times [0, 1]:$

$$P\left(X \le \frac{1}{2}\right) = C \left( \int_0^{1/2} e^x \, dx \right) \left( \int_0^1 e^y \, dy \right) = \frac{(\sqrt{e}-1)(e-1)}{(e-1)^2}$$
$$= \frac{\sqrt{e}-1}{e-1} = \frac{1}{\sqrt{e}+1} \approx 0.378.$$

Cálculo para Ciencia de Datos
(IMT2220)

Ayudantía 8

(d) Observamos que la respuesta de (b) es el cuadrado de esta. Como $p$ es simétrica en $x$ e $y$, también $P(Y \le 1/2) = 1/(\sqrt{e}+1)$, así que

$$P\left(X \le \frac{1}{2}, Y \le \frac{1}{2}\right) = P\left(X \le \frac{1}{2}\right) \cdot P\left(Y \le \frac{1}{2}\right).$$

Esto ocurre porque la densidad se separa como un producto, $C e^x e^y$: la información sobre $X$ no cambia lo que sabemos de $Y$. Esta propiedad se llama independencia, y la verán más adelante.

$$P\left((X,Y) \in \left[\frac{1}{2}, 1\right]^2\right) = C \left( \int_{1/2}^1 e^x \, dx \right)^2 = \frac{(e-\sqrt{e})^2}{(e-1)^2}$$
$$= \frac{(\sqrt{e}(\sqrt{e}-1))^2}{(\sqrt{e}-1)^2 (\sqrt{e}+1)^2} = \frac{e}{(\sqrt{e}+1)^2} \approx 0.387.$$

Es decir, cerca del 39% de los pedidos caen en el cuadrante del repartidor (con un modelo uniforme sería el 25%).

Para lo que cae fuera del cuadrante de (b) usamos el complemento:

$$P\left((X,Y) \notin \left[0, \frac{1}{2}\right]^2\right) = 1 - \frac{1}{(\sqrt{e}+1)^2} \approx 1 - 0.143 = 0.857.$$

Verificación: los dos cuadrantes restantes, $[0,1/2] \times [1/2, 1]$ y $[1/2, 1] \times [0,1/2]$, tienen cada uno probabilidad $C(\sqrt{e} - 1)(e - \sqrt{e}) = \sqrt{e}/(\sqrt{e}+1)^2 \approx 0.235$. Sumando los cuatro cuadrantes:

$$\frac{1 + 2\sqrt{e} + e}{(\sqrt{e}+1)^2} = \frac{(\sqrt{e}+1)^2}{(\sqrt{e}+1)^2} = 1.$$

Cálculo para Ciencia de Datos
(IMT2220)

Ayudantía 8

## Problema 4 (Propuesto)

Este problema usa regiones no rectangulares y cambio de orden de integración.

(a) Dibuje la región de integración, cambie el orden y calcule

$$\int_0^1 \int_{\sqrt{y}}^1 e^{x^3} \, dx \, dy.$$

(b) Dibuje la región de integración, cambie el orden y calcule

$$\int_0^2 \int_{y/2}^1 \cos(x^2) \, dx \, dy.$$

(c) Con la densidad del Problema 3, calcule la probabilidad de que el pedido esté a menos de 1 km del origen caminando por las calles, es decir, $P(X + Y < 1)$. Dibuje la región y escriba los límites con cortes verticales. ¿Cuánto vale $P(Y < X)$? Responda sin integrar.
