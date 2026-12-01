# Clase 24: Series de Fourier.

**Cálculo para Ciencia de Datos**
Capítulo 5. Análisis de Fourier.
Eduardo Cerpa
Instituto de Ingeniería Matemática y Computacional
Facultad de Matemáticas
Pontificia Universidad Católica de Chile
2do semestre 2026

## En la clase anterior

* Una señal periódica de período $T$ tiene frecuencia $f = 1/T$ (en $\text{Hz}$) y frecuencia angular $\omega = 2\pi f$.

* Una sinusoide tiene amplitud y fase, y se escribe de dos formas:

  $$
  A\sin(\omega t + \varphi) = a\cos(\omega t) + b\sin(\omega t), \qquad A = \sqrt{a^{2} + b^{2}}.
  $$

* **Producto interno de funciones:**

  $$
  \langle f, g \rangle = \int_{-\pi}^{\pi} f(x)g(x)\,dx, \qquad \Vert f \Vert^{2} = \int_{-\pi}^{\pi} f(x)^{2}\,dx.
  $$

* Norma (energía), distancia y ángulo entre funciones: $x$ y $\sin x$ forman un ángulo de $38.8^{\circ}$; si $f$ es impar y $g$ par, $\langle f, g \rangle = 0$.

## Objetivos de la Clase 24

1. Demostrar que $\{1, \cos kx, \sin kx\}$ es un conjunto ortogonal en $[-\pi, \pi]$.

2. Usar una proyección para medir cuánto hay de una frecuencia en una señal real.

3. Plantear la aproximación de una señal periódica por sinusoides como un problema de mejor aproximación (mínimos cuadrados).

4. Obtener los coeficientes de Fourier como coordenadas de una proyección ortogonal.

5. Calcular la serie de Fourier de la onda cuadrada, el diente de sierra y $\vert x \vert$, y adaptar las fórmulas a un período cualquiera $T$.

6. Enunciar el teorema de convergencia.

7. Leer el espectro de amplitudes de una señal.

## Ortogonalidad de las funciones trigonométricas

### Herramientas: integrales básicas e identidades

**Lema.** Para $n$ entero:

$$
\int_{-\pi}^{\pi} \cos(nx)\,dx = \begin{cases} 2\pi, & n = 0, \\ 0, & n \neq 0, \end{cases} \qquad \int_{-\pi}^{\pi} \sin(nx)\,dx = 0.
$$

**Prueba:** si $n \neq 0$, $\int_{-\pi}^{\pi} \cos(nx)\,dx = \left[\frac{\sin nx}{n}\right]_{-\pi}^{\pi} = 0$ porque $\sin(\pm n\pi) = 0$. La integral del seno es $0$ porque $\sin(nx)$ es impar.

**Identidades producto-suma** (de las fórmulas de $\cos(\alpha \pm \beta)$ y $\sin(\alpha \pm \beta)$):

$$
\begin{aligned} \sin\alpha\sin\beta &= \frac{1}{2}[\cos(\alpha - \beta) - \cos(\alpha + \beta)], \\ \cos\alpha\cos\beta &= \frac{1}{2}[\cos(\alpha - \beta) + \cos(\alpha + \beta)], \\ \sin\alpha\cos\beta &= \frac{1}{2}[\sin(\alpha + \beta) + \sin(\alpha - \beta)]. \end{aligned}
$$

Transforman un producto de dos oscilaciones en una suma de oscilaciones, que sabemos integrar.

### Teorema de ortogonalidad

**Teorema.** Sean $k, m \ge 1$ enteros. En $[-\pi, \pi]$:

$$
\int_{-\pi}^{\pi} \sin(kx)\sin(mx)\,dx = \int_{-\pi}^{\pi} \cos(kx)\cos(mx)\,dx = \begin{cases} 0, & k \neq m, \\ \pi, & k = m, \end{cases}
$$

$$
\int_{-\pi}^{\pi} \sin(kx)\cos(mx)\,dx = 0 \quad (\text{para todo } k, m),
$$

$$
\int_{-\pi}^{\pi} 1 \cdot \cos(kx)\,dx = \int_{-\pi}^{\pi} 1 \cdot \sin(kx)\,dx = 0, \qquad \int_{-\pi}^{\pi} 1 \cdot 1\,dx = 2\pi.
$$

En palabras: el conjunto

$$
\{1, \cos x, \sin x, \cos 2x, \sin 2x, \cos 3x, \sin 3x, \dots\}
$$

es **ortogonal**: dos funciones distintas del conjunto tienen producto interno $0$. Las normas son:

$$
\Vert 1 \Vert = \sqrt{2\pi}, \qquad \Vert \cos kx \Vert = \Vert \sin kx \Vert = \sqrt{\pi}.
$$

#### Demostración

* **Seno por seno.** Con $\alpha = kx$, $\beta = mx$:

  $$
  \int_{-\pi}^{\pi} \sin(kx)\sin(mx)\,dx = \frac{1}{2}\int_{-\pi}^{\pi} \cos((k - m)x)\,dx - \frac{1}{2}\int_{-\pi}^{\pi} \cos((k + m)x)\,dx.
  $$

  Como $k + m \ge 2$, la segunda integral es $0$ (lema). La primera es $0$ si $k \neq m$ y $2\pi$ si $k = m$. Resultado: $0$ si $k \neq m$, y $\frac{1}{2} \cdot 2\pi = \pi$ si $k = m$.

* **Coseno por coseno.** Igual, con signo $+$:

  $$
  \int_{-\pi}^{\pi} \cos(kx)\cos(mx)\,dx = \frac{1}{2}\int_{-\pi}^{\pi} \cos((k - m)x)\,dx + \frac{1}{2}\int_{-\pi}^{\pi} \cos((k + m)x)\,dx,
  $$

  que vale $0$ si $k \neq m$ y $\pi$ si $k = m$.

* **Seno por coseno.** $\sin(kx)\cos(mx)$ es producto de una función impar y una par, luego es impar y su integral en $[-\pi, \pi]$ es $0$. (También sale de la tercera identidad y el lema.)

* **Con la constante $1$.** Es el lema con $n = k \ge 1$.

### Ortogonalidad en un dibujo

* **Izquierda ($\sin x \cdot \sin 2x$):** el producto de dos frecuencias distintas oscila; las áreas positivas y negativas se cancelan exactamente: $\int = 0$.

* **Derecha ($\sin x \cdot \sin x$):** el producto de una frecuencia consigo misma es $\ge 0$; su integral es $\pi$ (el promedio de $\sin^{2}$ en un período es $\frac{1}{2}$).

> Dos tonos distintos son "perpendiculares".

### Como los ejes de $\mathbb{R}^{n}$

| Propiedad | $\mathbb{R}^{n}$ | Funciones en $[-\pi, \pi]$ | 
| ----- | ----- | ----- | 
| Base ortogonal | $e_{1}, \dots, e_{n}$ | $1, \cos x, \sin x, \cos 2x, \sin 2x, \dots$ | 
| $\text{Normas}^{2}$ | $\Vert e_{j} \Vert^{2} = 1$ | $2\pi$ (la constante) y $\pi$ (las demás) | 
| Coordenada | $x_{j} = \langle x, e_{j} \rangle$ | $\frac{\langle f, \phi \rangle}{\langle \phi, \phi \rangle}$ para cada $\phi$ de la lista | 
| Cantidad | $n$ direcciones | infinitas direcciones | 

**En segundos.** Con $x = 2\pi t$ (y usando la periodicidad para trasladar el intervalo), para enteros $k, m \ge 1$:

$$
\int_{0}^{1} \sin(2\pi kt)\sin(2\pi mt)\,dt = \begin{cases} 0, & k \neq m, \\ \frac{1}{2}, & k = m, \end{cases}
$$

y lo mismo para cosenos. Así, $\sin(2\pi \cdot 220\,t)$, $\sin(2\pi \cdot 440\,t)$ y $\sin(2\pi \cdot 660\,t)$ son ortogonales en $[0, 1]\text{ s}$.

Con las $8000$ muestras ocurre lo mismo:

$$
\sum_{n} \sin(2\pi \cdot 220\,t_{n})^{2} = 4000 = \frac{N}{2}, \qquad \sum_{n} \sin(2\pi \cdot 220\,t_{n})\sin(2\pi \cdot 440\,t_{n}) = 0.
$$

## Proyección sobre frecuencias

### Recuerdo: proyectar sobre una dirección

Si $u \neq 0$ (no necesariamente unitario), la proyección de $x$ sobre la recta generada por $u$ es:

$$
\text{proj}_{u}(x) = c\,u, \qquad c = \frac{\langle x, u \rangle}{\langle u, u \rangle}.
$$

* El error $e = x - cu$ es ortogonal a $u$.

* $cu$ es el múltiplo de $u$ más cercano a $x$: minimiza $\Vert x - \lambda u \Vert^{2}$ (mínimos cuadrados, Clase 10).

* Si $x = \sum_{j} c_{j}u_{j}$ con $u_{j}$ ortogonales, entonces cada coeficiente se obtiene por separado: $c_{j} = \langle x, u_{j} \rangle / \langle u_{j}, u_{j} \rangle$.

Lo mismo vale para funciones. La pregunta *"¿cuánto hay de la frecuencia $f$ en la señal $s$?"* se responde con:

$$
c(f) = \frac{\langle s, \phi_{f} \rangle}{\langle \phi_{f}, \phi_{f} \rangle}, \qquad \phi_{f}(t) = \sin(2\pi ft).
$$

### ¿Cuánto La hay en la señal medida?

Calculamos $c(f)$ con los $8000$ datos con ruido (producto interno de vectores):

| $f$ ($\text{Hz}$) | $\langle s, \phi_{f} \rangle$ | $\langle \phi_{f}, \phi_{f} \rangle$ | $c(f)$ con ruido | $c(f)$ señal limpia | 
| ----- | ----- | ----- | ----- | ----- | 
| $220$ | $4031.27$ | $4000$ | $1.0078$ | $1$ | 
| $440$ | $1978.96$ | $4000$ | $0.4947$ | $0.5$ | 
| $660$ | $1001.18$ | $4000$ | $0.2503$ | $0.25$ | 
| $300$ | $3.16$ | $4000$ | $0.0008$ | $0$ | 

Recuperamos las amplitudes $1, 0.5, 0.25$ de las tres notas, y nada de $300\text{ Hz}$, aunque en el gráfico de la señal no se veía ninguna de ellas.

### Barrido de frecuencias: un primer espectro

Repetimos el cálculo para cada frecuencia entera $f = 1, 2, \dots, 1000\text{ Hz}$: *(En la diapositiva 12 se muestra la gráfica con tres picos limpios en* $220\text{ Hz}: 1.008$*,* $440\text{ Hz}: 0.495$ *y* $660\text{ Hz}: 0.250$*; en las demás frecuencias* $\vert c(f) \vert \le 0.025$*). La gráfica de $c(f)$ contra $f$ es una primera versión del espectro de la señal.

### ¿Por qué funciona?

Escribamos la señal medida como $s = \phi_{220} + 0.5\,\phi_{440} + 0.25\,\phi_{660} + r$, con $r$ el ruido. Por linealidad y ortogonalidad:

$$
\langle s, \phi_{220} \rangle = \langle \phi_{220}, \phi_{220} \rangle + 0.5\underbrace{\langle \phi_{440}, \phi_{220} \rangle}_{=0} + 0.25\underbrace{\langle \phi_{660}, \phi_{220} \rangle}_{=0} + \langle r, \phi_{220} \rangle,
$$

luego

$$
c(220) = 1 + \frac{\langle r, \phi_{220} \rangle}{\langle \phi_{220}, \phi_{220} \rangle} = 1 + 0.0078.
$$

* La ortogonalidad aísla cada frecuencia: las otras notas no contaminan el coeficiente.

* El ruido es casi ortogonal a cada sinusoide: su aporte es del orden de $\sigma\sqrt{2/N} = 0.4\sqrt{2/8000} \approx 0.006$. Más muestras, menos error.

**Limitación:** usamos sólo $\sin(2\pi ft)$ porque las tres notas tienen fase $0$. Para una fase cualquiera necesitamos también $\cos(2\pi ft)$ (la forma $a\cos + b\sin$). Con todas las funciones de la base,

$$
s(x) \approx \frac{a_{0}}{2} + \sum_{k=1}^{n} (a_{k}\cos kx + b_{k}\sin kx) : \text{ la serie de Fourier.}
$$

## Polinomios trigonométricos y serie de Fourier

### Una nueva pregunta

La nota La compartida es una suma finita de tres sinusoides. Pero muchas señales reales no lo son:

* **Onda cuadrada:** el sonido de un sintetizador simple, o una señal digital que se enciende y apaga (un LED, un bit que alterna).

* **Diente de sierra:** un barrido que sube y vuelve a cero (el haz de un monitor antiguo, un oscilador de sintetizador).

Tienen saltos y esquinas. Ninguna suma finita de senos y cosenos (funciones suaves) puede ser igual a ellas.

### La idea de Fourier (1807)

Joseph Fourier, estudiando cómo se propaga el calor en una barra, afirmó algo sorprendente:

> **toda función periódica se puede escribir como una suma (infinita) de sinusoides.**

$$
f(x) \text{ "=" } a_{0} + \sum_{k=1}^{\infty} (a_{k}\cos kx + b_{k}\sin kx).
$$

Preguntas que responderemos hoy:

1. Si nos quedamos con finitos términos, ¿cuál es la mejor elección de los coeficientes?

2. ¿Cómo se calculan los coeficientes?

3. ¿En qué sentido la suma infinita es igual a $f$? ¿Qué pasa en los saltos?

4. ¿Cómo se lee la información de los coeficientes? (¿qué notas hay en un sonido?)

Trabajaremos primero con período $2\pi$ (variable $x \in [-\pi, \pi]$) y después con un período $T$ cualquiera.

### Polinomios trigonométricos

**Definición.** Un polinomio trigonométrico de orden $n$ es una función:

$$
g(x) = c_{0} + \sum_{k=1}^{n} (\alpha_{k}\cos kx + \beta_{k}\sin kx), \qquad c_{0}, \alpha_{k}, \beta_{k} \in \mathbb{R}.
$$

El conjunto de todos ellos es el subespacio:

$$
V_{n} = \text{span}\{1, \cos x, \sin x, \dots, \cos nx, \sin nx\}, \qquad \dim V_{n} = 2n + 1.
$$

* Cada $g \in V_{n}$ es $2\pi$-periódica y suave.

* Las $2n + 1$ funciones generadoras son ortogonales: son una base ortogonal de $V_{n}$.

* **Ejemplo:** la nota La, $\sin x + 0.5\sin 2x + 0.25\sin 3x$ (en la variable $x = 2\pi \cdot 220\,t$), está en $V_{3}$.

**Problema de mejor aproximación.** Dada $f$, encontrar:

$$
\min_{g \in V_{n}} \Vert f - g \Vert^{2} = \min_{g \in V_{n}} \int_{-\pi}^{\pi} (f(x) - g(x))^{2}\,dx.
$$

### Ya resolvimos este problema en $\mathbb{R}^{n}$

| Objeto | Datos en $\mathbb{R}^{n}$ | Señales | 
| ----- | ----- | ----- | 
| objeto | vector $x$ | función $f$ | 
| producto interno | $x \cdot y = \sum_{i} x_{i}y_{i}$ | $\langle f, g \rangle = \int_{-\pi}^{\pi} fg$ | 
| subespacio | $\text{span}\{u_{1}, \dots, u_{m}\}$ | $V_{n}$ | 
| mejor aproximación | proyección ortogonal | $S_{n}f$ (hoy) | 
| coordenada | $\frac{\langle x, u_{j} \rangle}{\Vert u_{j} \Vert^{2}}$ | $\frac{\langle f, \cos kx \rangle}{\Vert \cos kx \Vert^{2}}$ | 
| error | $e \perp \text{subespacio}$ | $f - S_{n}f \perp V_{n}$ | 

La única diferencia: los vectores tienen infinitas coordenadas y las sumas son integrales.

### Coeficientes y serie de Fourier

**Definición.** Sea $f$ $2\pi$-periódica e integrable en $[-\pi, \pi]$. Sus coeficientes de Fourier son:

$$
a_{0} = \frac{1}{2\pi}\int_{-\pi}^{\pi} f(x)\,dx, \qquad a_{k} = \frac{1}{\pi}\int_{-\pi}^{\pi} f(x)\cos kx\,dx, \qquad b_{k} = \frac{1}{\pi}\int_{-\pi}^{\pi} f(x)\sin kx\,dx \quad (k \ge 1).
$$

La suma parcial de orden $n$ y la serie de Fourier son:

$$
S_{n}f(x) = a_{0} + \sum_{k=1}^{n} (a_{k}\cos kx + b_{k}\sin kx), \qquad f \sim a_{0} + \sum_{k=1}^{\infty} (a_{k}\cos kx + b_{k}\sin kx).
$$

* $a_{0}$ es el promedio de $f$ (el "nivel continuo" de la señal).

* **Convención:** usamos $a_{0} = \text{promedio}$, sin dividir por $2$. Algunos libros escriben $\frac{a_{0}}{2}$ con $a_{0} = \frac{1}{\pi}\int f$: es la misma serie.

* El símbolo $\sim$ dice "tiene serie"; cuándo es $=$ lo veremos con el teorema de convergencia.

### Teorema de mejor aproximación

**Teorema.** Sea $f$ integrable en $[-\pi, \pi]$ y $n \ge 0$. Entonces:

1. El error es ortogonal a $V_{n}$: $\langle f - S_{n}f, g \rangle = 0$ para todo $g \in V_{n}$.

2. $S_{n}f$ es la mejor aproximación: $\Vert f - S_{n}f \Vert \le \Vert f - g \Vert$ para todo $g \in V_{n}$.

**Demostración.**

1. Basta probarlo para las funciones de la base. Por ortogonalidad, de $S_{n}f$ sólo sobrevive el término en $\cos jx$:

   $$
   \langle f - S_{n}f, \cos jx \rangle = \langle f, \cos jx \rangle - a_{j}\Vert \cos jx \Vert^{2} = \pi a_{j} - \pi a_{j} = 0.
   $$

   Igual con $1$ y $\sin jx$.

2. Si $g \in V_{n}$, entonces $S_{n}f - g \in V_{n}$ es ortogonal al error, y por Pitágoras:

   $$
   \Vert f - g \Vert^{2} = \Vert f - S_{n}f \Vert^{2} + \Vert S_{n}f - g \Vert^{2} \ge \Vert f - S_{n}f \Vert^{2}.
   $$

**Consecuencia.** $S_{n+1}f$ es al menos tan buena como $S_{n}f$ (pues $V_{n} \subset V_{n+1}$), y agregar términos no cambia los coeficientes ya calculados.

### Atajo: funciones pares e impares

Recordemos: $f$ es par si $f(-x) = f(x)$ e impar si $f(-x) = -f(x)$. En $[-\pi, \pi]$:

$$
\int_{-\pi}^{\pi} (\text{impar})\,dx = 0, \qquad \int_{-\pi}^{\pi} (\text{par})\,dx = 2\int_{0}^{\pi} (\text{par})\,dx.
$$

Como $\cos kx$ es par y $\sin kx$ es impar:

| $f$ | Coeficientes | Serie | 
| ----- | ----- | ----- | 
| **par** | $b_{k} = 0$, $a_{k} = \frac{2}{\pi}\int_{0}^{\pi} f(x)\cos kx\,dx$ | sólo cosenos | 
| **impar** | $a_{k} = 0$ ($k \ge 0$), $b_{k} = \frac{2}{\pi}\int_{0}^{\pi} f(x)\sin kx\,dx$ | sólo senos | 

Esto reduce el trabajo a la mitad. La onda cuadrada y el diente de sierra son impares; $\vert x \vert$ es par.

## Ejemplos clásicos y convergencia

### Ejemplo 1: la onda cuadrada

Sea $f$ la función $2\pi$-periódica con:

$$
f(x) = \begin{cases} -1, & -\pi < x < 0, \\ 1, & 0 < x < \pi. \end{cases}
$$

Es impar, luego $a_{k} = 0$ y:

$$
b_{k} = \frac{2}{\pi}\int_{0}^{\pi} \sin kx\,dx = \frac{2}{\pi}\left[-\frac{\cos kx}{k}\right]_{0}^{\pi} = \frac{2}{\pi k}(1 - \cos k\pi) = \frac{2}{\pi k}(1 - (-1)^{k}).
$$

Es decir,

$$
b_{k} = \begin{cases} \frac{4}{\pi k}, & k \text{ impar}, \\ 0, & k \text{ par}, \end{cases} \qquad f \sim \frac{4}{\pi}\left(\sin x + \frac{\sin 3x}{3} + \frac{\sin 5x}{5} + \cdots\right).
$$

* Sólo aparecen los armónicos impares $k = 1, 3, 5, \dots$

* Los coeficientes decaen lentamente, como $1/k$.

* $b_{1} = 4/\pi \approx 1.273$: la sinusoide que mejor imita a la onda cuadrada es más alta que ella.

**Sumas parciales:** al aumentar $n$, $S_{n}f$ se pega a $f$ lejos de los saltos.

* En los saltos ($x = 0, \pm\pi$) todas las sumas valen $0$: el promedio entre $-1$ y $1$.

* Junto a cada salto queda una oscilación que se angosta pero no baja: el **fenómeno de Gibbs** (más adelante).

* Error relativo $\Vert f - S_{n}f \Vert / \Vert f \Vert$: $0.435$ ($n = 1$), $0.315$ ($n = 3$), $0.201$ ($n = 9$), $0.125$ ($n = 25$).

### Ejemplo 2: el diente de sierra

Sea $f$ la función $2\pi$-periódica con $f(x) = x$ en $(-\pi, \pi)$. Es impar, así que $a_{k} = 0$. Integrando por partes ($u = x$, $dv = \sin kx\,dx$):

$$
\int_{0}^{\pi} x\sin kx\,dx = \left[-\frac{x\cos kx}{k}\right]_{0}^{\pi} + \frac{1}{k}\int_{0}^{\pi} \cos kx\,dx = -\frac{\pi\cos k\pi}{k} + 0 = \frac{\pi(-1)^{k+1}}{k}.
$$

Luego:

$$
b_{k} = \frac{2}{\pi} \cdot \frac{\pi(-1)^{k+1}}{k} = \frac{2(-1)^{k+1}}{k}, \qquad x \sim 2\left(\sin x - \frac{\sin 2x}{2} + \frac{\sin 3x}{3} - \cdots\right).
$$

Aparecen todos los armónicos, con decaimiento $1/k$. El salto de $\pi$ a $-\pi$ en $x = \pm\pi$ produce la misma oscilación.

### Ejemplo 3: una señal continua, $f(x) = \vert x \vert$

Sea $f$ $2\pi$-periódica con $f(x) = \vert x \vert$ en $[-\pi, \pi]$ (una onda triangular: continua, con esquinas). Es par, así que $b_{k} = 0$, $a_{0} = \frac{1}{\pi}\int_{0}^{\pi} x\,dx = \frac{\pi}{2}$ y, por partes:

$$
a_{k} = \frac{2}{\pi}\int_{0}^{\pi} x\cos kx\,dx = \frac{2}{\pi}\left(0 - \frac{1}{k}\int_{0}^{\pi} \sin kx\,dx\right) = \frac{2}{\pi k^{2}}((-1)^{k} - 1).
$$

Así $a_{k} = -\frac{4}{\pi k^{2}}$ ($k$ impar), $a_{k} = 0$ ($k$ par) y:

$$
\vert x \vert \sim \frac{\pi}{2} - \frac{4}{\pi}\left(\cos x + \frac{\cos 3x}{9} + \frac{\cos 5x}{25} + \cdots\right).
$$

Ahora los coeficientes decaen como $1/k^{2}$: con $n = 3$ ya es difícil distinguir $S_{n}f$ de $f$.

### ¿Qué tan rápido converge? Saltos vs. esquinas

Error relativo en energía $\Vert f - S_{n}f \Vert / \Vert f \Vert$ (calculado numéricamente):

| Función | $A_{k} \sim$ | $n = 1$ | $n = 3$ | $n = 9$ | $n = 25$ | $n = 100$ | 
| ----- | ----- | ----- | ----- | ----- | ----- | ----- | 
| onda cuadrada | $1/k$ | $0.435$ | $0.315$ | $0.201$ | $0.125$ | $0.064$ | 
| diente de sierra | $1/k$ | $0.626$ | $0.415$ | $0.253$ | $0.154$ | $0.078$ | 
| $\vert x \vert$ | $1/k^{2}$ | $0.060$ | $0.024$ | $0.0063$ | $0.0015$ | $0.0002$ | 

* **Con saltos:** para dividir el error por $2$ hay que usar unos $4$ veces más términos.

* **Con esquinas pero sin saltos:** el error cae mucho más rápido. El error máximo de $S_{25}$ para $\vert x \vert$ es $0.025$; para la onda cuadrada sigue siendo $1$ (justo en el salto).

> $\text{señal más suave} \implies \text{coeficientes más chicos} \implies \text{menos términos.}$ Esta idea es la base de la compresión.

### Teorema de convergencia (Dirichlet)

**Definición.** $f$ es $C^{1}$ a trozos en $[-\pi, \pi]$ si hay finitos puntos $-\pi = x_{0} < x_{1} < \dots < x_{m} = \pi$ tales que en cada $(x_{j-1}, x_{j})$ la función $f$ es derivable con $f^{\prime}$ continua, y $f$ y $f^{\prime}$ tienen límites laterales finitos en cada $x_{j}$.

**Teorema (Dirichlet).** Sea $f$ $2\pi$-periódica y $C^{1}$ a trozos. Entonces, para todo $x \in \mathbb{R}$:

$$
\lim_{n \rightarrow \infty} S_{n}f(x) = \frac{f(x^{+}) + f(x^{-})}{2}.
$$

En particular, $S_{n}f(x) \rightarrow f(x)$ en todo punto donde $f$ es continua; en un salto, la serie converge al promedio de los límites laterales.

**Complemento.** Si además $f$ es continua en todo $\mathbb{R}$ (como $\vert x \vert$), la convergencia es uniforme: $\max_{x} \vert f(x) - S_{n}f(x) \vert \rightarrow 0$.

Las tres funciones de los ejemplos son $C^{1}$ a trozos. La onda cuadrada y el diente de sierra convergen en cada punto, pero no uniformemente.

### Aplicación: una serie para $\pi$

La onda cuadrada es continua en $x = \pi/2$ y vale $1$. Como $\sin\frac{k\pi}{2} = 1, -1, 1, -1, \dots$ para $k = 1, 3, 5, 7, \dots$, el teorema da:

$$
1 = \frac{4}{\pi}\left(1 - \frac{1}{3} + \frac{1}{5} - \frac{1}{7} + \cdots\right) \implies 1 - \frac{1}{3} + \frac{1}{5} - \frac{1}{7} + \cdots = \frac{\pi}{4}
$$

(serie de Leibniz). Con $N$ términos, $4\left(1 - \frac{1}{3} + \dots \pm \frac{1}{2N-1}\right)$ vale:

| $N$ | $1$ | $3$ | $10$ | $100$ | $1000$ | 
| ----- | ----- | ----- | ----- | ----- | ----- | 
| aproximación de $\pi$ | $4$ | $3.4667$ | $3.0418$ | $3.1316$ | $3.1406$ | 

Converge, pero lentamente (error $\approx 1/N$): es el mismo decaimiento $1/k$ de los coeficientes.

**En los saltos:** en $x = 0$ todas las sumas valen $0 = \frac{1 + (-1)}{2}$. Para el diente de sierra en $x = \pi$: $S_{n}f(\pi) = 0 = \frac{\pi + (-\pi)}{2}$, aunque "$f(\pi) = \pi$".

## Período $T$ cualquiera y espectro de amplitudes

### Señales de período $T$ cualquiera

Las señales reales no tienen período $2\pi$: la nota La tiene $T = \frac{1}{220}\text{ s}$, un latido $T \approx 0.8\text{ s}$, la temperatura diaria $T = 24\text{ h}$. Si $f(t)$ tiene período $T$, el cambio de variable $t = \frac{T}{2\pi}x$ la lleva a una función de $x$ con período $2\pi$. Las fórmulas quedan:

$$
f(t) \sim a_{0} + \sum_{k=1}^{\infty} \left(a_{k}\cos\frac{2\pi kt}{T} + b_{k}\sin\frac{2\pi kt}{T}\right)
$$

$$
a_{0} = \frac{1}{T}\int_{0}^{T} f(t)\,dt, \qquad a_{k} = \frac{2}{T}\int_{0}^{T} f(t)\cos\frac{2\pi kt}{T}\,dt, \qquad b_{k} = \frac{2}{T}\int_{0}^{T} f(t)\sin\frac{2\pi kt}{T}\,dt.
$$

El término $k$ tiene frecuencia $k/T\text{ Hz}$: la fundamental es $1/T$ y las demás son sus armónicos $2/T, 3/T, \dots$ Se puede integrar sobre cualquier intervalo de largo $T$.

* **Ejemplos:** La: $220, 440, 660, \dots\text{ Hz}$. Latido: $1.25, 2.5, 3.75, \dots\text{ Hz}$. Temperatura: $1, 2, 3, \dots$ ciclos por día.

### Espectro de amplitudes

Sabemos que para cada $k$ el par de términos de la serie es una sola sinusoide:

$$
a_{k}\cos\frac{2\pi kt}{T} + b_{k}\sin\frac{2\pi kt}{T} = A_{k}\sin\left(\frac{2\pi kt}{T} + \varphi_{k}\right), \qquad A_{k} = \sqrt{a_{k}^{2} + b_{k}^{2}}.
$$

$A_{k}$ mide cuánto de la frecuencia $k/T$ hay en la señal; $\varphi_{k}$ dice cuándo empieza.

**Definición.** El **espectro de amplitudes** de $f$ es el gráfico de barras de $A_{k}$ versus la frecuencia $k/T$.

| Señal ($T = \frac{1}{220}\text{ s}$) | $A_{k}$ | Frecuencias presentes | 
| ----- | ----- | ----- | 
| La compartido | $1, 0.5, 0.25$ | $220, 440, 660\text{ Hz}$ | 
| onda cuadrada | $\frac{4}{\pi k}$, $k$ impar | $220, 660, 1100, 1540, \dots$ | 
| diente de sierra (amplitud $\pi$) | $\frac{2}{k}$ | $220, 440, 660, 880, \dots$ | 

El espectro olvida la fase. Para muchas tareas (reconocer una nota, detectar una vibración anómala en un motor) basta con las amplitudes.

### Dos espectros de amplitudes

*(En la diapositiva 30 se comparan dos gráficos de barras de* $A_{k}$ *vs. frecuencia en* $\text{Hz}$*):*

* **Izquierda:** onda cuadrada de $220\text{ Hz}$, $A_{k} = \frac{4}{\pi k}$ en $220k\text{ Hz}$ ($k$ impar): $1.273, 0.424, 0.255, 0.182, \dots$

* **Derecha:** proyecciones de la señal compartida (con ruido) en múltiplos de $220\text{ Hz}$: $1.008, 0.495, 0.250$ y luego valores $< 0.02$ (ruido).

## Ejercicios y Resumen

### Ejercicios

1. Proyecte $f(x) = x$ sobre $\sin x$ en $[-\pi, \pi]$: calcule $c = \langle x, \sin x \rangle / \langle \sin x, \sin x \rangle$.

2. Sin calcular la integral del cuadrado directamente, use la ortogonalidad para obtener la energía $\int_{-\pi}^{\pi} (2\sin x + \cos 3x)^{2}\,dx$.

3. Sin calcular integrales, encuentre la serie de Fourier de $f(x) = \sin^{3} x$. (Indicación: $\sin 3x = 3\sin x - 4\sin^{3} x$.) ¿Para qué $n$ se cumple $S_{n}f = f$?

4. Sea $f$ $2\pi$-periódica con $f(x) = x^{2}$ en $[-\pi, \pi]$.
   * (a) Explique por qué $b_{k} = 0$ y calcule $a_{0}$ y $a_{k}$.
   * (b) Evalúe la serie en $x = \pi$ (justifique con el teorema de Dirichlet) y deduzca el valor de $\sum_{k \ge 1} \frac{1}{k^{2}}$.

5. Una señal digital on-off vale $1$ en $\left[0, \frac{T}{2}\right)$ y $0$ en $\left[\frac{T}{2}, T\right)$, con $T = 1\text{ ms}$. Escriba $f = \frac{1}{2}(1 + q)$, con $q$ una onda cuadrada, y obtenga su serie. Dé las frecuencias (en $\text{Hz}$) y amplitudes de sus tres primeros armónicos no nulos.

6. Una onda cuadrada salta entre $-3$ y $3$. ¿A qué valor converge su serie en el salto? ¿Aproximadamente cuál es el máximo de $S_{99}f$?

#### Respuestas

1. $\langle x, \sin x \rangle = 2\pi$ y $\langle \sin x, \sin x \rangle = \pi$, luego $c = 2$. La mejor aproximación de $x$ por un múltiplo de $\sin x$ es $2\sin x$.

2. $\Vert 2\sin x + \cos 3x \Vert^{2} = 4\Vert \sin x \Vert^{2} + \Vert \cos 3x \Vert^{2} + 4\langle \sin x, \cos 3x \rangle = 4\pi + \pi + 0 = 5\pi$ (Pitágoras).

3. $\sin^{3} x = \frac{3}{4}\sin x - \frac{1}{4}\sin 3x$: $b_{1} = \frac{3}{4}$, $b_{3} = -\frac{1}{4}$, los demás coeficientes son $0$. $S_{n}f = f$ para $n \ge 3$ (ya está en $V_{3}$).

4. (a) $f$ es par. $a_{0} = \frac{\pi^{2}}{3}$, $a_{k} = \frac{4(-1)^{k}}{k^{2}}$.
   (b) $f$ es continua en $x = \pi$, luego $\pi^{2} = \frac{\pi^{2}}{3} + \sum_{k} \frac{4(-1)^{k}}{k^{2}}(-1)^{k}$, es decir $\sum_{k=1}^{\infty} \frac{1}{k^{2}} = \frac{\pi^{2}}{6} \approx 1.6449$.

5. $a_{0} = \frac{1}{2}$, $a_{k} = 0$, $b_{k} = \frac{2}{\pi k}$ para $k$ impar ($0$ para $k$ par). Armónicos: $1000\text{ Hz}$ con $A_{1} = \frac{2}{\pi} \approx 0.637$; $3000\text{ Hz}$ con $0.212$; $5000\text{ Hz}$ con $0.127$.

6. Al promedio $0$. El salto es $h = 6$; el máximo es $\approx 3 \cdot 1.179 \approx 3.54$ (sobrepaso $\approx 0.09 \cdot 6$).

### Resumen

* $\{1, \cos kx, \sin kx\}_{k \ge 1}$ es ortogonal en $[-\pi, \pi]$, con $\Vert 1 \Vert^{2} = 2\pi$ y $\Vert \cos kx \Vert^{2} = \Vert \sin kx \Vert^{2} = \pi$.

* **Coeficiente de una frecuencia** $=$ coordenada de una proyección: $c = \langle s, \phi \rangle / \langle \phi, \phi \rangle$. Con la señal medida obtuvimos $1.008, 0.495, 0.250$ en $220, 440, 660\text{ Hz}$ y $\approx 0$ en $300\text{ Hz}$.

* Aproximar $f$ por un polinomio trigonométrico de orden $n$ es un problema de mínimos cuadrados en el subespacio $V_{n}$.

* Por ortogonalidad, las ecuaciones normales son diagonales y la solución es la proyección $S_{n}f$, con:

  $$
  a_{0} = \frac{1}{2\pi}\int f, \qquad a_{k} = \frac{1}{\pi}\int f\cos kx, \qquad b_{k} = \frac{1}{\pi}\int f\sin kx.
  $$

  El error $f - S_{n}f$ es ortogonal a $V_{n}$. Pares: sólo cosenos. Impares: sólo senos. Período $T$: frecuencias $k/T$.

* **Dirichlet:** si $f$ es $C^{1}$ a trozos, $S_{n}f(x) \rightarrow \frac{f(x^{+}) + f(x^{-})}{2}$.

* Saltos $\implies$ coeficientes $\sim 1/k$; esquinas sin saltos $\implies \sim 1/k^{2}$: convergencia más rápida.

* **Espectro** $A_{k} = \sqrt{a_{k}^{2} + b_{k}^{2}}$ vs. $k/T$: muestra qué frecuencias componen la señal y con qué amplitud.

* **Próxima clase:** energía de una señal y el teorema de Parseval. Muestreo y aliasing.