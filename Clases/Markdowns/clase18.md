# Clase 18: Densidad conjunta y Teorema de Fubini

**Cálculo para Ciencia de Datos**
Capítulo 4. Integración en varias variables.
Eduardo Cerpa
Instituto de Ingeniería Matemática y Computacional
Facultad de Matemáticas
Pontificia Universidad Católica de Chile
2do semestre 2026

## Objetivos de la Clase 18

1. Definir una densidad conjunta y calcular probabilidades de regiones.

2. Calcular integrales dobles como integrales iteradas (Teorema de Fubini).

3. Describir regiones del plano (tipo I y tipo II) y elegir o cambiar el orden de integración.

## Densidad de probabilidad en dos variables

Elegimos un estudiante al azar y medimos el par $(X,Y) = (\text{altura}, \text{peso})$. Es un **vector aleatorio**: un punto de $\mathbb{R}^{2}$ que depende del azar.

**Definición.** $p:\mathbb{R}^{2}\rightarrow\mathbb{R}$ es una **densidad conjunta** si:

$$
p(x,y) \ge 0, \qquad \iint_{\mathbb{R}^{2}} p(x,y)\,dA = 1.
$$

El vector aleatorio $(X, Y)$ tiene densidad $p$ si, para cada región $D$:

$$
\mathbb{P}((X,Y) \in D) = \iint_{D} p(x,y)\,dA.
$$

> **Cuidado:** $p(x,y)$ no es la probabilidad del punto $(x, y)$; es probabilidad por unidad de área. La probabilidad de cualquier punto o curva es $0$.

En la práctica, la integral sobre $\mathbb{R}^{2}$ se reduce a la región donde $p > 0$.

### El caso más simple: densidad uniforme

Un dron entrega paquetes y, por error de GPS, aterriza en un punto al azar de un terreno $R = [0, 200] \times [0, 100]$ (en metros). "Al azar" significa que todos los puntos del rectángulo tienen la misma oportunidad de recibir al dron, es decir, ese vector aleatorio tiene densidad constante:

$$
p(x,y) = C \quad \text{en } R, \qquad p = 0 \quad \text{fuera de } R.
$$

**Normalización:**

$$
1 = \iint_{R} C\,dA = C \cdot \text{Área}(R) = 20000\,C \implies C = \frac{1}{20000}.
$$

**Probabilidad de una zona:** si hay una piscina $D = [50, 80] \times [20, 40]$:

$$
\mathbb{P}((X,Y) \in D) = \iint_{D} \frac{1}{20000}\,dA = \frac{\text{Área}(D)}{\text{Área}(R)} = \frac{600}{20000} = 0.03.
$$

> Con densidad uniforme, probabilidad $=$ fracción del área.

### Una densidad no uniforme

Consideremos en $R = [0,1]^{2}$ la función:

$$
p(x,y) = \frac{3}{2}(x^{2} + y^{2}), \qquad p = 0 \quad \text{fuera de } R.
$$

Es no negativa y toma valores mayores en los puntos lejos del origen (más específicamente en los puntos cerca de $(1, 1)$).

¿Es una densidad? ¿Cuánto vale $\mathbb{P}\left(X \le \frac{1}{2}, Y \le \frac{1}{2}\right)$? Aún no sabemos calcular la integral exacta, pero podemos aproximarla con sumas de Riemann, usando $k \times k$ celdas y el centro de cada celda para evaluar:

| $k$ | $\iint_{[0,1]^{2}} p\,dA \approx$ | $\iint_{[0, \frac{1}{2}]^{2}} p\,dA \approx$ | 
| ----- | ----- | ----- | 
| $2$ | $0.9375$ | $0.0586$ | 
| $4$ | $0.9844$ | $0.0615$ | 
| $10$ | $0.9975$ | $0.0623$ | 
| $100$ | $0.99998$ | $0.06250$ | 

Las sumas se acercan a $1$ (sí parece ser densidad) y a $\frac{1}{16} = 0.0625$. Con densidad uniforme sería $\frac{1}{4}$: esta densidad (de serlo) pone poca probabilidad cerca del origen.

#### Ejemplo: la primera suma de Riemann a mano

Con $k = 2$: cuatro celdas de área $\Delta A = \frac{1}{4}$ y centros $\left(\frac{1}{4}, \frac{1}{4}\right), \left(\frac{3}{4}, \frac{1}{4}\right), \left(\frac{1}{4}, \frac{3}{4}\right), \left(\frac{3}{4}, \frac{3}{4}\right)$.

Los valores de $x^{2} + y^{2}$ en esos centros son $\frac{2}{16}, \frac{10}{16}, \frac{10}{16}, \frac{18}{16}$. Entonces:

$$
S = \frac{3}{2}\left(\frac{2 + 10 + 10 + 18}{16}\right) \cdot \frac{1}{4} = \frac{3}{2} \cdot \frac{40}{16} \cdot \frac{1}{4} = \frac{15}{16} = 0.9375.
$$

> **Ejercicio:** repita el cálculo con $k = 2$ en el cuadrado $[0, \frac{1}{2}]^{2}$ (centros en $\frac{1}{8}$ y $\frac{3}{8}$) y verifique el valor $0.0586$ de la tabla.

### Propiedades de la integral doble

Para funciones integrables en $D$:

* **Linealidad:** $\iint_{D} (\alpha f + \beta g)\,dA = \alpha\iint_{D} f\,dA + \beta\iint_{D} g\,dA$.

* **Aditividad:** si $D = D_{1} \cup D_{2}$ con interiores disjuntos,

  $$
  \iint_{D} f\,dA = \iint_{D_{1}} f\,dA + \iint_{D_{2}} f\,dA.
  $$

* **Monotonía:** si $f \le g$, entonces $\iint_{D} f\,dA \le \iint_{D} g\,dA$.

**Lectura probabilística:**

* La probabilidad de dos regiones disjuntas se suma.

* Si $D_{1} \subset D_{2}$, entonces $\mathbb{P}(D_{1}) \le \mathbb{P}(D_{2})$.

* $\mathbb{P}((X,Y) \notin D) = 1 - \mathbb{P}((X,Y) \in D)$.

## ¿Datos o modelo? y Nuevas preguntas

### ¿Datos o modelo?

Volvamos a los estudiantes. Tenemos dos formas de responder "¿qué fracción cae en $D$?":

* **Con los datos:** contar. Vimos que $200$ de $1000$ estudiantes están en $[170, 180] \times [60, 70]$.

* **Con un modelo:** proponer una densidad $p(x,y)$ que describa la nube y calcular $\iint_{D} p\,dA$.

**¿Por qué querríamos un modelo?**

* Sirve para estudiantes nuevos, no solo para los $1000$ observados.

* Responde para cualquier región, aunque no esté formada por celdas.

* Resume la nube en pocos parámetros (centro, dispersión, correlación).

### Adelanto: regiones que no son rectángulos

El índice de masa corporal es $\text{IMC} = \dfrac{\text{peso}}{(\text{altura en m})^{2}}$. La región "sobrepeso" es:

$$
D = \left\{(x,y) : y > 25\left(\frac{x}{100}\right)^{2}\right\},
$$

limitada por una parábola, no por rectas. *(La diapositiva 10 muestra la gráfica del plano altura-peso con la región* $\text{IMC} > 25$ *sombreada sobre la curva parabólica).*

En los datos, $85$ de $1000$ estudiantes ($8.5\%$) están en $D$. Para calcular $\iint_{D} p(x,y)\,dA$ con un modelo necesitamos integrar sobre regiones limitadas por curvas.

### Nuevas preguntas

Seguimos con la nube altura-peso de $N = 1000$ estudiantes:

1. Tenemos la información conjunta $(X,Y)$. ¿Cómo se distribuye sólo la altura $X$?

2. ¿Cómo calculamos la probabilidad de una región no rectangular?

   * $\text{IMC} > 25$: la región está bajo/sobre una parábola.

   * "Una variable es mayor que la otra": regiones tipo $\{(x,y) \text{ tales que } y > x\}$.

La herramienta matemática común:

$$
\text{integrar en dos variables} = \text{integrar dos veces en una variable}
$$

pero hay que hacerlo con cuidado (**Teorema de Fubini**).

## De las secciones al Teorema de Fubini en rectángulos

### Sumar una columna del histograma 2D

Tomemos la columna de altura $[170, 175)$ del histograma 2D de la Clase 17 (celdas de $5\text{ cm} \times 5\text{ kg}$):

| Peso (kg) | $n_{ij}$ | 
| ----- | ----- | 
| $[50, 55)$ | $6$ | 
| $[55, 60)$ | $17$ | 
| $[60, 65)$ | $52$ | 
| $[65, 70)$ | $74$ | 
| $[70, 75)$ | $43$ | 
| $[75, 80)$ | $14$ | 
| $[80, 85)$ | $5$ | 
| **Total** | $211$ | 

Al sumar la columna olvidamos el peso: $211$ estudiantes miden entre $170$ y $175$ cm, pesen lo que pesen.

### Todas las columnas: el histograma de la altura

Haciendo lo mismo con cada columna obtenemos el histograma de la altura con intervalos de $5$ cm:

| Altura desde | $135$ | $140$ | $145$ | $150$ | $155$ | $160$ | $165$ | $170$ | $175$ | $180$ | $185$ | $190$ | $195$ | 
| ----- | ----- | ----- | ----- | ----- | ----- | ----- | ----- | ----- | ----- | ----- | ----- | ----- | ----- | 
| $n_{i} = \sum_{j} n_{ij}$ | $1$ | $4$ | $12$ | $40$ | $68$ | $165$ | $197$ | $211$ | $153$ | $99$ | $34$ | $10$ | $6$ | 

**CHEQUEO:** Juntando de a dos se recupera la tabla de la Clase 17: $1 + 4 = 5$, $12 + 40 = 52$, $\dots$, $197 + 211 = 408$.

En términos de densidades de histograma ($\Delta x = \Delta y = 5$):

$$
\underbrace{\frac{n_{i}}{N\Delta x}}_{\text{densidad 1D de la altura}} = \sum_{j} \frac{n_{ij}}{N\Delta x} = \sum_{j} \underbrace{\frac{n_{ij}}{N\Delta x\,\Delta y}}_{h_{ij}\text{ (densidad 2D)}} \Delta y.
$$

Al refinar, la suma en $j$ se convierte en una integral en $y$:

$$
\text{densidad de la altura en } x \approx \int p(x,y)\,dy.
$$

Una idea que formalizaremos: **acumular por secciones (Fubini)**.

### Acumular por secciones

En una suma de Riemann sobre $R = [a,b] \times [c,d]$ con celdas $\Delta x \times \Delta y$, podemos sumar primero cada columna:

$$
\sum_{i} \sum_{j} f(x_{i}, y_{j})\Delta y\,\Delta x = \sum_{i} \underbrace{\left(\sum_{j} f(x_{i}, y_{j})\Delta y\right)}_{\approx A(x_{i})} \Delta x \approx \int_{a}^{b} A(x)\,dx,
$$

donde:

$$
A(x) = \int_{c}^{d} f(x,y)\,dy
$$

es el área de la sección del sólido en $x$ fijo. *(En la diapositiva 14 se muestra en rojo la sección* $x = 0.6$ *bajo* $f(x,y) = \frac{3}{2}(x^{2} + y^{2})$*, cuya área se denota* $A(0.6)$*)*.

$$
\text{Volumen} = \text{suma de secciones} \times \text{espesor}.
$$

Es lo que hicimos con el histograma: sumar cada columna y luego sumar las columnas.

### Teorema de Fubini en rectángulos

**Teorema (Fubini).** Sea $f$ continua en el rectángulo $R = [a,b] \times [c,d]$. Entonces:

$$
\iint_{R} f(x,y)\,dA = \int_{a}^{b}\left(\int_{c}^{d} f(x,y)\,dy\right)dx = \int_{c}^{d}\left(\int_{a}^{b} f(x,y)\,dx\right)dy.
$$

* En la integral interior, la otra variable se trata como una constante.

* **Notación:** $\int_{a}^{b}\int_{c}^{d} f\,dy\,dx$ significa que primero se integra en $y$ (el diferencial interior va con la integral interior).

* Los dos órdenes dan lo mismo: cortes verticales o cortes horizontales.

> **Extensión útil.** El teorema sigue valiendo si $f$ es acotada y sus discontinuidades están contenidas en un número finito de curvas suaves. Esto incluye las densidades que saltan a cero en el borde de su región (como la uniforme de la Clase 17).

### Ejemplos en rectángulos

#### Ejemplo: los dos órdenes

Calcule $\iint_{R} (xy + y^{2})\,dA$ con $R = [0,2] \times [0,1]$.

* **Primero $y$, luego $x$ (cortes verticales):**

  $$
  \int_{0}^{1} (xy + y^{2})\,dy = \frac{x}{2} + \frac{1}{3}, \qquad \int_{0}^{2} \left(\frac{x}{2} + \frac{1}{3}\right)dx = 1 + \frac{2}{3} = \frac{5}{3}.
  $$

* **Primero $x$, luego $y$ (cortes horizontales):**

  $$
  \int_{0}^{2} (xy + y^{2})\,dx = 2y + 2y^{2}, \qquad \int_{0}^{1} (2y + 2y^{2})\,dy = 1 + \frac{2}{3} = \frac{5}{3}.
  $$

#### Ejemplo: ¿es una densidad de probabilidad?

Sea $p(x,y) = \dfrac{3}{2}(x^{2} + y^{2})$ en $[0,1]^{2}$ (y $0$ fuera). Con Fubini:

$$
\int_{0}^{1} \frac{3}{2}(x^{2} + y^{2})\,dy = \frac{3}{2}\left(x^{2} + \frac{1}{3}\right),
$$

$$
\iint_{[0,1]^{2}} p(x,y)\,dA = \int_{0}^{1} \frac{3}{2}\left(x^{2} + \frac{1}{3}\right)dx = \frac{3}{2}\left(\frac{1}{3} + \frac{1}{3}\right) = 1.
$$

Como además $p \ge 0$, sí es una densidad, exactamente.

Anteriormente vimos que las sumas de Riemann daban $0.9375, 0.9844, 0.9975, 0.99998$ ($k = 2, 4, 10, 100$), que se acercaban a $1$. Ahora sabemos que el límite es exactamente $1$.

#### El mismo ejemplo: la probabilidad $\frac{1}{16}$

$$
\mathbb{P}\left(X \le \frac{1}{2}, Y \le \frac{1}{2}\right) = \int_{0}^{1/2}\int_{0}^{1/2} \frac{3}{2}(x^{2} + y^{2})\,dy\,dx.
$$

* **Integral interior ($x$ fijo):**

  $$
  \int_{0}^{1/2} \frac{3}{2}(x^{2} + y^{2})\,dy = \frac{3}{2}\left(\frac{x^{2}}{2} + \frac{1}{24}\right).
  $$

* **Integral exterior:**

  $$
  \int_{0}^{1/2} \frac{3}{2}\left(\frac{x^{2}}{2} + \frac{1}{24}\right)dx = \frac{3}{2}\left(\frac{1}{48} + \frac{1}{48}\right) = \frac{3}{2} \cdot \frac{1}{24} = \frac{1}{16} = 0.0625.
  $$

Coincide con el límite de las sumas de Riemann ($0.0586, 0.0615, 0.0623, 0.06250$).

> **Moraleja:** Fubini reemplaza un límite de sumas dobles por dos integrales de una variable, que sabemos calcular con primitivas.

## Regiones generales: Tipo I y Tipo II

### Regiones tipo I y tipo II

* **Tipo I (cortes verticales):**

  $$
  D_{1} = \{a \le x \le b, \; g_{1}(x) \le y \le g_{2}(x)\}
  $$

  $$
  \iint_{D_{1}} f\,dA = \int_{a}^{b}\int_{g_{1}(x)}^{g_{2}(x)} f(x,y)\,dy\,dx
  $$

* **Tipo II (cortes horizontales):**

  $$
  D_{2} = \{c \le y \le d, \; h_{1}(y) \le x \le h_{2}(y)\}
  $$

  $$
  \iint_{D_{2}} f\,dA = \int_{c}^{d}\int_{h_{1}(y)}^{h_{2}(y)} f(x,y)\,dx\,dy
  $$

**Teorema.** Si $g_{1} \le g_{2}$ y $h_{1} \le h_{2}$ (todas son funciones continuas) y $f$ es continua en $D_{1}$ y $D_{2}$, entonces las fórmulas son válidas.

**Idea:** extender $f$ por $0$ a un rectángulo que contiene $D$ y aplicar Fubini (con la extensión a discontinuidades en curvas).

### Procedimiento para poner los límites

1. **Dibujar** la región $D$ y marcar las curvas que la limitan (y sus intersecciones).

2. **Elegir el orden.** Para integrar primero en $y$: trazar un corte vertical en un $x$ fijo.

3. **Leer los límites interiores:** el corte entra a $D$ por la curva $y = g_{1}(x)$ y sale por $y = g_{2}(x)$. Estos límites pueden depender de $x$.

4. **Leer los límites exteriores:** el rango de $x$ que recorren los cortes, $a \le x \le b$. Son números.

5. **Verificar:** si $f = 1$, la integral debe dar el área de $D$.

Si los cortes verticales entran o salen por curvas distintas en distintas partes de $D$, conviene usar cortes horizontales, o dividir $D$ en trozos (aditividad).

> Los límites exteriores **nunca** dependen de las variables de integración.

### Ejemplos sobre regiones generales

#### Ejemplo: un triángulo en los dos órdenes

Sea $T = \{(x,y) : 0 \le y \le x \le 1\}$. Calcule $\iint_{T} xy\,dA$.

* **Tipo I** (corte vertical en $x$: $y$ va de $0$ a $x$):

  $$
  \int_{0}^{1}\int_{0}^{x} xy\,dy\,dx = \int_{0}^{1} \frac{x^{3}}{2}\,dx = \frac{1}{8}.
  $$

* **Tipo II** (corte horizontal en $y$: $x$ va de $y$ a $1$):

  $$
  \int_{0}^{1}\int_{y}^{1} xy\,dx\,dy = \int_{0}^{1} \frac{y(1 - y^{2})}{2}\,dy = \frac{1}{2}\left(\frac{1}{2} - \frac{1}{4}\right) = \frac{1}{8}.
  $$

**Verificación con $f = 1$:** $\int_{0}^{1}\int_{0}^{x} dy\,dx = \int_{0}^{1} x\,dx = \frac{1}{2} = \text{Área}(T)$.

**Errores típicos:**

* escribir $\int_{0}^{1}\int_{0}^{1} xy\,dy\,dx$ (eso es el cuadrado),

* dejar una $x$ en los límites exteriores.

#### Cambiar el orden: un orden imposible, otro fácil

$$
I = \int_{0}^{1}\int_{y}^{1} e^{x^{2}}\,dx\,dy.
$$

La función $e^{x^{2}}$ no tiene primitiva elemental: la integral interior no se puede calcular con fórmulas.

* **Leer la región de los límites:** $0 \le y \le 1$, $y \le x \le 1$. Es el triángulo $T$ del ejemplo anterior.

* **Describirla como tipo I:** $0 \le x \le 1$, $0 \le y \le x$.

$$
I = \int_{0}^{1}\int_{0}^{x} e^{x^{2}}\,dy\,dx = \int_{0}^{1} x\,e^{x^{2}}\,dx = \left[\frac{1}{2}e^{x^{2}}\right]_{0}^{1} = \frac{e - 1}{2} \approx 0.859.
$$

El factor $x$ que aparece al integrar en $y$ es justo lo que necesita la sustitución $u = x^{2}$.

> Cambiar el orden $=$ dibujar la región y describirla de la otra manera.

## Densidad marginal

**Definición.** Si $(X, Y)$ tiene densidad conjunta $p$, las **densidades marginales** son:

$$
p_{X}(x) = \int_{-\infty}^{\infty} p(x,y)\,dy, \qquad p_{Y}(y) = \int_{-\infty}^{\infty} p(x,y)\,dx.
$$

**¿Por qué es la densidad de $X$?** Por Fubini:

$$
\mathbb{P}(a \le X \le b) = \mathbb{P}((X,Y) \in [a,b] \times \mathbb{R}) = \int_{a}^{b}\left(\int_{-\infty}^{\infty} p(x,y)\,dy\right)dx = \int_{a}^{b} p_{X}(x)\,dx.
$$

* **Lectura:** integrar la variable que no nos interesa. Es la versión continua de sumar las columnas del histograma 2D.

* **Verificación:** $p_{X} \ge 0$ y $\int_{-\infty}^{\infty} p_{X}(x)\,dx = \iint_{\mathbb{R}^{2}} p\,dA = 1$: es una densidad de una variable.

En la práctica, $p(x,y) = 0$ fuera de una región $D$, y la integral en $y$ recorre sólo el corte vertical de $D$ en $x$.

### Ejemplos de marginales

#### Ejemplo: marginal de $\frac{3}{2}(x^{2} + y^{2})$

Para $0 \le x \le 1$ (y $p_{X} = 0$ fuera):

$$
p_{X}(x) = \int_{0}^{1} \frac{3}{2}(x^{2} + y^{2})\,dy = \frac{3}{2}x^{2} + \frac{1}{2}.
$$

**Verificación:**

$$
\int_{0}^{1} \left(\frac{3}{2}x^{2} + \frac{1}{2}\right)dx = \frac{1}{2} + \frac{1}{2} = 1. \quad \checkmark
$$

**Una probabilidad (área sombreada):**

$$
\mathbb{P}\left(X \le \frac{1}{2}\right) = \int_{0}^{1/2} \left(\frac{3}{2}x^{2} + \frac{1}{2}\right)dx = \frac{1}{16} + \frac{1}{4} = \frac{5}{16}.
$$

Por simetría, $p_{Y}(y) = \frac{3}{2}y^{2} + \frac{1}{2}$ y $\mathbb{P}\left(Y \le \frac{1}{2}\right) = \frac{5}{16}$.

> **Observe:** $\mathbb{P}\left(X \le \frac{1}{2}, Y \le \frac{1}{2}\right) = \frac{1}{16} = 0.0625$, pero $\frac{5}{16} \cdot \frac{5}{16} = \frac{25}{256} \approx 0.098$. Volveremos a este fenómeno más adelante.

#### Marginal en una región no rectangular

Uniforme en el triángulo $T = \{x \ge 0, \; y \ge 0, \; x + y \le 2\}$, con $p(x,y) = \frac{1}{2}$. El corte vertical en $x$ va de $y = 0$ a $y = 2 - x$: el límite depende de $x$.

$$
p_{X}(x) = \int_{0}^{2-x} \frac{1}{2}\,dy = \frac{2 - x}{2}, \qquad 0 \le x \le 2 \quad (p_{X} = 0 \text{ fuera}).
$$

Cortes largos (cerca de $x = 0$) acumulan más probabilidad que cortes cortos: la marginal es triangular, aunque la conjunta sea constante.

* **Verificación:** $\int_{0}^{2} \frac{2 - x}{2}\,dx = 1$.

* **Ejemplo:** $\mathbb{P}\left(X \le \frac{1}{2}\right) = \int_{0}^{1/2} \left(1 - \frac{x}{2}\right)dx = \frac{7}{16}$.

## Ejercicios y Resumen

### Ejercicios

1. Calcule $\iint_{R} x\,e^{xy}\,dA$ con $R = [0,1] \times [0,1]$. ¿Qué orden conviene?

2. Dibuje la región, cambie el orden y calcule $\int_{0}^{1}\int_{y}^{1} \frac{\sin x}{x}\,dx\,dy$.

3. Un punto se elige al azar (uniforme) en $T = \{0 \le x \le y \le 1\}$. Determine la constante $C$ de la densidad y las marginales $p_{X}, p_{Y}$.

> **Respuestas:** 1) $e - 2 \approx 0.718$ (primero en $y$). 2) $1 - \cos 1 \approx 0.460$. 3) $C = 2$, $p_{X} = 2(1 - x)$, $p_{Y} = 2y$ en $[0,1]$.

### Resumen

* Una densidad conjunta cumple $p \ge 0$ y $\iint p\,dA = 1$, y $\mathbb{P}((X,Y) \in D) = \iint_{D} p\,dA$.

* **Densidad uniforme:** probabilidad $=$ fracción de área.

* **Fubini:** si $f$ es continua en $[a,b] \times [c,d]$, $\iint_{R} f\,dA = \int_{a}^{b}\int_{c}^{d} f\,dy\,dx = \int_{c}^{d}\int_{a}^{b} f\,dx\,dy$. Es acumular por secciones, como sumar columnas de un histograma.

* **Regiones tipo I / II:** los límites interiores se leen en un corte y pueden depender de la otra variable; los exteriores son números.

* Cambiar el orden puede transformar una integral imposible en una fácil.

* Dada una densidad conjunta de dos variables aleatorias, se puede definir la densidad marginal de cada una de ellas.