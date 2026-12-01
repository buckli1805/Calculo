# Ayudantía 8
Kevin Cardemil
kevin.cardemil@uc.cl

## I. Resumen de Contenido

### La integral doble
Si $f : \mathbb{R}^2 \to \mathbb{R}$ es continua en un rectángulo $R = [a, b] \times [c, d]$, la integral doble $\iint_R f \, dA$ es la suma de densidades locales $\times$ área local sobre $R$.

**Nota**
Pueden pensar que la integral doble $\iint_R f \, dA$ consiste en calcular el «volumen»: una base $R$ por una altura $f$ (es decir, base $\times$ altura).

Según qué represente $f$, la integral es:

| Si $f$ es... | $\iint_R f \, dA$ es... |
| :----------- | :---------------------- |
| la altura de un cuerpo | el volumen del cuerpo |
| una densidad de masa (e.g. $\rho$ en dos dimensiones [kg/m²]) | la masa de una lámina plana (de dos dimensiones) |
| una densidad de probabilidad | la probabilidad del evento $R$ |

### Teorema de Fubini
Si $f: \mathbb{R}^2 \to \mathbb{R}$ es continua en $R = [a, b] \times [c, d]$, la integral doble se calcula como dos integrales de una variable, en cualquier orden:

$$\iint_R f \, dA = \int_a^b \left( \int_c^d f(x, y) \, dy \right) \, dx = \int_c^d \left( \int_a^b f(x, y) \, dx \right) \, dy.$$

En la integral de adentro, la otra variable se trata como constante.

**Nota**
Aunque ambos órdenes dan lo mismo, uno puede ser mucho más fácil. Si en un orden aparece una integración por partes difícil (o imposible), pruebe el otro.

**Nota**
Si $f(x, y) = g(x)h(y)$, la integral se separa:

$$\iint_R g(x)h(y) \, dA = \left( \int_a^b g(x) \, dx \right) \left( \int_c^d h(y) \, dy \right)$$

### Densidad conjunta
**Definición**
$p : \mathbb{R}^2 \to \mathbb{R}$ es una **densidad conjunta** si $p(x, y) \ge 0$ y $\iint_{\mathbb{R}^2} p \, dA = 1$.
Si el punto aleatorio $(X, Y)$ tiene densidad $p$, entonces

$$P((X,Y) \in D) = \iint_D p \, dA$$

para cualquier región $D \subset \mathbb{R}^2$.

**Ejemplo**
Si $D = [a, b] \times [c, d]$ la integral se convierte en lo que ya conocemos: $P((X,Y) \in D) = \int_a^b \int_c^d p(x, y) \, dy \, dx$.

### Regiones no rectangulares (para el propuesto)
*   **Tipo I** (cortes verticales): si $D = \{a \le x \le b, g_1(x) \le y \le g_2(x)\}$, entonces

    $$\iint_D f \, dA = \int_a^b \int_{g_1(x)}^{g_2(x)} f(x, y) \, dy \, dx.$$

*   **Tipo II** (cortes horizontales): si $D = \{c \le y \le d, h_1(y) \le x \le h_2(y)\}$, entonces

    $$\iint_D f \, dA = \int_c^d \int_{h_1(y)}^{h_2(y)} f(x, y) \, dx \, dy.$$

Para **cambiar el orden**: dibujar la región a partir de los límites, trazar un corte en la otra dirección, leer los límites de adentro (pueden depender de la otra variable) y luego los de afuera, que **siempre son números**.

## II. Ejercicios

### Problema 1
Calcule las siguientes integrales dobles.
*   (a) $\iint_R (x + 2y) \, dA$, con $R = [0, 2] \times [0, 1]$. Hágalo en los dos órdenes y compruebe que obtiene lo mismo.
*   (b) $\iint_R e^{x+y} \, dA$, con $R = [0, 1] \times [0, 1]$.
*   (c) $\iint_R \sin(x + y) \, dA$, con $R = [0, \pi/2] \times [0, \pi/2]$.

### Problema 2
*   (a) Calcule $\iint_R y e^{xy} \, dA$, con $R = [0, 1] \times [0, 2]$. ¿Qué orden de integración conviene? ¿Qué pasa si intenta el otro?
*   (b) Calcule $\iint_R \frac{x}{1+xy} \, dA$, con $R = [0, 1] \times [0, 1]$.
*   (c) Calcule el volumen del sólido que está bajo el paraboloide $z = 4 - x^2 - 2y^2$ y sobre el cuadrado $[0, 1] \times [0, 1]$ del plano $xy$. Haga un bosquejo del sólido.

### Problema 3
Una aplicación de delivery atiende una zona cuadrada de 1 km $\times$ 1 km, que representamos como $Q = [0, 1] \times [0, 1]$. El centro comercial está en la esquina $(1, 1)$, y por eso los pedidos tienden a concentrarse cerca de ella. Se propone modelar la ubicación $(X, Y)$ de un pedido con la densidad

$$p(x, y) = \begin{cases} C e^{x+y} & \text{si } (x, y) \in Q \\ 0 & \text{si no.} \end{cases}$$

*   (a) Usando el Problema 1, encuentre $C$ para que $p$ sea una densidad conjunta. ¿Puede $p(x, y)$ ser mayor que 1? ¿Es eso un problema?
*   (b) Calcule la probabilidad de que un pedido caiga en el cuadrante $[0, 1/2] \times [0, 1/2]$, el más alejado del centro comercial. Compárela con la que daría un modelo uniforme en $Q$.
*   (c) Calcule $P(X \le 1/2)$, es decir, la probabilidad de que el pedido caiga en la mitad izquierda de la zona. ¿Qué relación observa entre su respuesta y la de (b)?
*   (d) La empresa quiere poner un repartidor fijo en el cuadrante $[1/2, 1] \times [1/2, 1]$. ¿Qué fracción de los pedidos caen ahí? ¿Y qué fracción cae fuera del cuadrante de (b)?

### Problema 4 (Propuesto)
Este problema usa regiones no rectangulares y cambio de orden de integración.
*   (a) Dibuje la región de integración, cambie el orden y calcule

    $$\int_0^1 \int_{\sqrt{y}}^1 e^{x^3} \, dx \, dy.$$

*   (b) Dibuje la región de integración, cambie el orden y calcule

    $$\int_0^2 \int_{y/2}^1 \cos(x^2) \, dx \, dy.$$

*   (c) Con la densidad del Problema 3, calcule la probabilidad de que el pedido esté a menos de 1 km del origen caminando por las calles, es decir, $P(X + Y < 1)$. Dibuje la región y escriba los límites con cortes verticales. ¿Cuánto vale $P(Y < X)$? Responda sin integrar.
