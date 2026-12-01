# Clase 23: Señales, frecuencias y ortogonalidad.

**Cálculo para Ciencia de Datos**
Capítulo 5. Análisis de Fourier.
Eduardo Cerpa
Instituto de Ingeniería Matemática y Computacional
Facultad de Matemáticas
Pontificia Universidad Católica de Chile
2do semestre 2026

## En la clase anterior

Cerramos el Capítulo 4. Integración en varias variables:

* Integrales dobles y triples como límites de sumas de Riemann; Fubini; cambios de variables (polares, cilíndricas, esféricas).

* Densidades, esperanza y varianza; la normal y $\int_{-\infty}^{\infty} e^{-x^{2}}\,dx = \sqrt{\pi}$.

* La maldición de la dimensionalidad: en $\mathbb{R}^{n}$ el volumen se va a la cáscara.

Hasta ahora los datos eran nubes de puntos: cada fila de una tabla es un punto de $\mathbb{R}^{n}$. En este último capítulo los datos son señales: una cantidad que varía en el tiempo (audio, sensores, electrocardiogramas, temperatura).

**Capítulo 5:** descomponer una señal en frecuencias.

## Objetivos de la Clase 23

1. Describir una señal periódica con su período, frecuencia, amplitud y fase.

2. Escribir una sinusoide con fase como combinación de un coseno y un seno.

3. Ver una señal muestreada como un vector y una señal continua como una función, con un producto interno dado por una integral.

4. Trasladar a funciones la norma, la distancia y el ángulo de $\mathbb{R}^{n}$, y medir cuán parecidas son dos señales.

## Un nuevo tipo de dato: la señal

Una señal es una función $s(t)$ que registra una cantidad a lo largo del tiempo (o del espacio).

| Señal | Variable $t$ | Qué se repite |
| ----- | ----- | ----- |
| Audio (micrófono) | segundos | la vibración de una cuerda |
| Electrocardiograma | segundos | cada latido ($\approx 0.8\text{ s}$) |
| Temperatura de una ciudad | horas | el ciclo diario ($24\text{ h}$) y anual |
| Acelerómetro de un motor | segundos | cada vuelta del eje |
| Imagen (una fila de píxeles) | posición | texturas, franjas |

Muchas señales son (casi) repetitivas. Primero se tiende a pensar en recuperar y registrar cuánto vale $s$ en el instante $t$, PERO se puede cambiar la mirada y preguntarse:

> **¿Qué ritmos (frecuencias) componen la señal, y con qué intensidad?**

### La señal del capítulo

Un micrófono graba $1$ segundo de una nota musical, con $8000$ mediciones por segundo. *(En la diapositiva 6 se muestran los primeros* $20\text{ ms}$ *de presión vs. tiempo).*

En azul la señal limpia; en gris la que realmente medimos, con ruido. Suena como un La ($220\text{ Hz}$): el patrón se repite cada $\approx 4.5\text{ ms}$ (líneas punteadas). Pero no es una sinusoide simple. ¿Qué frecuencias contiene?

### Las tres preguntas del capítulo

Usaremos esta señal durante todo el capítulo para responder:

1. **¿Qué frecuencias contiene la señal?**

2. **¿Cómo le quito el ruido?**

3. **¿Cómo la guardo con menos números?**

Las tres respuestas usan la misma idea, que ya conocemos: **escribir el dato en una base ortogonal adecuada y mirar sus coordenadas.** En Fourier esa base está fija: senos y cosenos.

**Hoy:** qué es una frecuencia, y cómo medir con un producto interno qué tan parecidas son dos señales.

## Señales periódicas y sinusoides

### Señales periódicas

**Definición.** Una función $s : \mathbb{R} \rightarrow \mathbb{R}$ es periódica de período $T > 0$ si:

$$
s(t + T) = s(t) \qquad \text{para todo } t \in \mathbb{R}.
$$

Si $T$ es un período, también lo son $2T, 3T, \dots$ El menor período positivo (si existe) es el período fundamental.

* **Frecuencia:** número de ciclos por unidad de tiempo,

  $$
  f = \frac{1}{T} \qquad [\text{Hz} = \text{ciclos por segundo}].
  $$

* **Frecuencia angular:** radianes por unidad de tiempo, $\omega = 2\pi f = \frac{2\pi}{T}$.

**Ejemplos:** un latido cada $0.8\text{ s}$ tiene $f = 1.25\text{ Hz}$ ($75$ latidos por minuto); el ciclo diario de temperatura tiene $T = 24\text{ h}$; la nota La de $220\text{ Hz}$ tiene $T = 1/220\text{ s} \approx 4.55\text{ ms}$.

### La sinusoide

La señal periódica más simple es:

$$
s(t) = A\sin(\omega t + \varphi), \qquad A > 0.
$$

* $A$: amplitud (volumen del sonido, intensidad del ciclo).

* $\omega = 2\pi f$: frecuencia angular; el período es $T = 2\pi/\omega$.

* $\varphi$: fase; desplaza la curva a la izquierda en $\varphi/\omega$ (en gris, $\varphi = 0$).

### Frecuencia y oído

El oído humano percibe la frecuencia como la altura del tono (grave o agudo) y la amplitud como el volumen. Rango audible: aproximadamente $20\text{ Hz}$ a $20\,000\text{ Hz}$.

| Nota | $f$ ($\text{Hz}$) | $T$ ($\text{ms}$) | $\omega$ ($\text{rad/s}$) |
| ----- | ----- | ----- | ----- |
| La2 | $110$ | $9.09$ | $220\pi$ |
| La3 | $220$ | $4.55$ | $440\pi$ |
| La4 (diapasón) | $440$ | $2.27$ | $880\pi$ |
| Mi5 (aprox.) | $660$ | $1.52$ | $1320\pi$ |

* Duplicar la frecuencia sube el tono una octava: $\text{La3} \rightarrow \text{La4}$.

* Un instrumento que toca La3 no produce sólo $220\text{ Hz}$: también vibra en $2 \cdot 220, \; 3 \cdot 220, \dots$ (los **armónicos**). La proporción de armónicos es el **timbre**: por eso un violín y una flauta suenan distinto con la misma nota.

### Suma de sinusoides

Nuestra señal limpia es una fundamental más dos armónicos:

$$
s(t) = 1.0\sin(2\pi \cdot 220\,t) + 0.5\sin(2\pi \cdot 440\,t) + 0.25\sin(2\pi \cdot 660\,t).
$$

Los períodos de las componentes son $\frac{1}{220}$, $\frac{1}{440}$, $\frac{1}{660}\text{ s}$. Todos dividen a $\frac{1}{220}$, luego $s\left(t + \frac{1}{220}\right) = s(t)$: la suma tiene período $\frac{1}{220}\text{ s}$.

En general, si las frecuencias son $f_{1}, \dots, f_{n}$ enteras, la suma tiene período $1/\text{mcd}(f_{1}, \dots, f_{n})$.

### ¿Siempre es periódica una suma?

* **Ejemplo.** $u(t) = \sin(2\pi \cdot 220\,t) + \sin(2\pi \cdot 330\,t)$ (un La y un Mi: una quinta). Como $\text{mcd}(220, 330) = 110$, el período es $\frac{1}{110}$: el patrón tarda más en repetirse que cada componente.

* **Ejemplo.** $g(t) = \cos 4t + \sin 6t$. Los períodos son $\frac{\pi}{2}$ y $\frac{\pi}{3}$. El menor número que es múltiplo entero de ambos es $\pi$ ($= 2 \cdot \frac{\pi}{2} = 3 \cdot \frac{\pi}{3}$), luego $g$ tiene período $\pi$.

* **Contraejemplo.** $h(t) = \sin t + \sin(\sqrt{2}t)$ no es periódica. Si lo fuera con período $T$, se puede probar que $T$ tendría que ser múltiplo de $2\pi$ y de $2\pi/\sqrt{2}$, es decir, $T = 2\pi k = \sqrt{2}\pi m$ con $k, m$ enteros positivos, y entonces $\sqrt{2} = 2k/m$ sería racional.

> Suma de sinusoides periódica $\iff$ cocientes $f_{i}/f_{j}$ racionales.

En este capítulo trabajaremos con señales periódicas, o con un trozo de señal que imaginamos repetido.

### Amplitud y fase con dos coeficientes

Por la fórmula del seno de una suma:

$$
A\sin(\omega t + \varphi) = A\sin\varphi\cos\omega t + A\cos\varphi\sin\omega t.
$$

Es decir,

$$
A\sin(\omega t + \varphi) = a\cos\omega t + b\sin\omega t, \qquad a = A\sin\varphi, \quad b = A\cos\varphi.
$$

De vuelta: el punto $(b, a)$ tiene coordenadas polares $(A, \varphi)$:

$$
A = \sqrt{a^{2} + b^{2}}, \qquad \cos\varphi = \frac{b}{A}, \qquad \sin\varphi = \frac{a}{A}.
$$

* **Ejemplo.** $2\sin\left(t + \frac{\pi}{6}\right) = 2\sin\frac{\pi}{6}\cos t + 2\cos\frac{\pi}{6}\sin t = \cos t + \sqrt{3}\sin t$.

* **Ejemplo.** $\cos t - \sin t$: $a = 1$, $b = -1$, $A = \sqrt{2}$, luego $\cos\varphi = -\frac{1}{\sqrt{2}}$, $\sin\varphi = \frac{1}{\sqrt{2}}$, $\varphi = \frac{3\pi}{4}$ y

  $$
  \cos t - \sin t = \sqrt{2}\sin\left(t + \frac{3\pi}{4}\right).
  $$

### ¿Por qué preferimos $a\cos\omega t + b\sin\omega t$?

* En la forma $A\sin(\omega t + \varphi)$ la fase aparece dentro del seno: la expresión no es lineal en $\varphi$.

* En la forma $a\cos\omega t + b\sin\omega t$ los parámetros aparecen linealmente: es una combinación lineal de dos funciones fijas.

Por lo tanto, todas las sinusoides de frecuencia $\omega$ (con cualquier amplitud y fase) forman un subespacio de dimensión $2$:

$$
\{A\sin(\omega t + \varphi)\} = \{a\cos\omega t + b\sin\omega t : a, b \in \mathbb{R}\} = \text{span}\{\cos\omega t, \sin\omega t\}.
$$

Para cada frecuencia usaremos dos funciones base: $\cos\omega t$ y $\sin\omega t$. Medir cuánto hay de una frecuencia será encontrar dos coordenadas $(a, b)$, y la amplitud será $\sqrt{a^{2} + b^{2}}$. Las coordenadas se calculan con productos internos: necesitamos un producto interno entre señales.

## Producto interno, norma y ortogonalidad de señales

### Una señal muestreada es un vector

El micrófono mide cada $\Delta t = \frac{1}{8000}\text{ s}$. Un segundo de audio es la lista:

$$
s = (s_{0}, s_{1}, \dots, s_{7999}) \in \mathbb{R}^{8000}, \qquad s_{n} = s(t_{n}), \quad t_{n} = n\,\Delta t.
$$

| $n$ | $t_{n}$ ($\text{s}$) | limpia | con ruido |
| ----- | ----- | ----- | ----- |
| $0$ | $0.000000$ | $0.000000$ | $-0.317249$ |
| $1$ | $0.000125$ | $0.465163$ | $0.561391$ |
| $2$ | $0.000250$ | $0.872635$ | $0.114105$ |
| $\vdots$ | $\vdots$ | $\vdots$ | $\vdots$ |

Con las herramientas del curso, para la señal limpia $l$ y la medida $s$:

$$
\Vert s - l \Vert = 36.10, \qquad \sqrt{\frac{1}{8000}\sum_{n} (s_{n} - l_{n})^{2}} = 0.404 \approx \sigma = 0.4, \qquad \cos\theta = \frac{\langle s, l \rangle}{\Vert s \Vert\,\Vert l \Vert} = 0.896.
$$

La distancia mide el ruido; la similitud coseno dice que, aún con ruido, $s$ apunta casi en la dirección de $l$.

### El producto interno como integral

Para dos señales muestreadas en $[0, 1]$ con $N$ muestras, usamos $\Delta t = \frac{1}{N}$ para obtener:

$$
\frac{1}{N}\langle f, g \rangle = \sum_{n=0}^{N-1} f(t_{n})g(t_{n})\,\Delta t \xrightarrow[N \rightarrow \infty]{} \int_{0}^{1} f(t)g(t)\,dt.
$$

¡Es una suma de Riemann! Al muestrear cada vez más fino, el producto interno de vectores se convierte en una integral. OJO: dividimos por $N$ el producto interno de vectores para tener la convergencia; para $N$ fijo, ese factor no afecta al producto interno.

**Definición.** Para $f, g$ continuas a trozos en $[-\pi, \pi]$, definimos un nuevo producto interno:

$$
\langle f, g \rangle = \int_{-\pi}^{\pi} f(x)g(x)\,dx.
$$

Cumple las propiedades del producto interno de $\mathbb{R}^{n}$:

* simetría: $\langle f, g \rangle = \langle g, f \rangle$; linealidad: $\langle \alpha f + \beta h, g \rangle = \alpha\langle f, g \rangle + \beta\langle h, g \rangle$;

* $\langle f, f \rangle \ge 0$, y si $f$ es continua, $\langle f, f \rangle = 0$ sólo si $f = 0$.

Usamos $[-\pi, \pi]$ porque es un período de $\sin x$ y $\cos x$; más adelante cambiaremos de escala.

### Norma, energía, distancia y ángulo

Todo lo que hicimos en $\mathbb{R}^{n}$ con el producto interno se traslada a funciones:

| Concepto | En $\mathbb{R}^{n}$ | Para funciones en $[-\pi, \pi]$ |
| ----- | ----- | ----- |
| $\text{Norma}^{2}$ | $\Vert x \Vert^{2} = \sum x_{n}^{2}$ | $\Vert f \Vert^{2} = \int_{-\pi}^{\pi} f(x)^{2}\,dx$ |
| Distancia | $\Vert x - y \Vert$ | $\Vert f - g \Vert = \left(\int_{-\pi}^{\pi} (f - g)^{2}\,dx\right)^{1/2}$ |
| Ángulo | $\cos\theta = \frac{\langle x, y \rangle}{\Vert x \Vert\,\Vert y \Vert}$ | $\cos\theta = \frac{\langle f, g \rangle}{\Vert f \Vert\,\Vert g \Vert}$ |
| Ortogonales | $\langle x, y \rangle = 0$ | $\langle f, g \rangle = 0$ |

En física y en procesamiento de señales, $\Vert f \Vert^{2}$ se llama **energía** de la señal.

### Ejemplo: ¿qué tan parecidas son $x$ y $\sin x$?

En $[-\pi, \pi]$, integrando por partes:

$$
\langle x, \sin x \rangle = \int_{-\pi}^{\pi} x\sin x\,dx = \left[-x\cos x\right]_{-\pi}^{\pi} + \int_{-\pi}^{\pi} \cos x\,dx = 2\pi + 0 = 2\pi.
$$

Además:

$$
\Vert x \Vert^{2} = \int_{-\pi}^{\pi} x^{2}\,dx = \frac{2\pi^{3}}{3}, \qquad \Vert \sin x \Vert^{2} = \int_{-\pi}^{\pi} \sin^{2} x\,dx = \pi.
$$

Luego:

$$
\cos\theta = \frac{2\pi}{\sqrt{2\pi^{3}/3}\sqrt{\pi}} = \frac{\sqrt{6}}{\pi} \approx 0.780, \qquad \theta \approx 38.8^{\circ}.
$$

> **Simetría útil:** si $f$ es impar y $g$ es par en un intervalo $[-A, A]$, entonces $fg$ es impar y $\langle f, g \rangle = 0$. Por ejemplo $\langle x, \cos x \rangle = 0$ y $\langle \sin x, 1 \rangle = 0$.

## Ejercicios y Resumen

### Ejercicios

1. Calcule $\langle \sin 2x, \sin 3x \rangle = \int_{-\pi}^{\pi} \sin 2x\sin 3x\,dx$ usando una identidad producto-suma.

2. Calcule la norma de $\cos 3x$ en $[-\pi, \pi]$.

3. Determine el período de $\sin(2\pi \cdot 150\,t) + \sin(2\pi \cdot 250\,t)$ ($t$ en segundos) y de $\cos 4t + \sin 6t$.

4. Escriba $3\sin\left(t + \frac{\pi}{3}\right)$ en la forma $a\cos t + b\sin t$.

5. Calcule el ángulo entre $f(x) = x$ y $g(x) = 1$ en $[-\pi, \pi]$, y entre $f(x) = \vert x \vert$ y $g(x) = 1$.

#### Respuestas

1. $\sin 2x\sin 3x = \frac{1}{2}[\cos x - \cos 5x]$; ambas integrales son $0$: $\langle \sin 2x, \sin 3x \rangle = 0$.

2. $\Vert \cos 3x \Vert^{2} = \pi$, luego $\Vert \cos 3x \Vert = \sqrt{\pi} \approx 1.772$.

3. $\text{mcd}(150, 250) = 50$: período $\frac{1}{50}\text{ s} = 20\text{ ms}$. Para $\cos 4t + \sin 6t$: período $\pi$.

4. $3\sin\left(t + \frac{\pi}{3}\right) = \frac{3\sqrt{3}}{2}\cos t + \frac{3}{2}\sin t$.

5. $x$ es impar y $1$ es par: $\langle x, 1 \rangle = 0$, ángulo $90^{\circ}$. Para $\vert x \vert$: $\langle \vert x \vert, 1 \rangle = \pi^{2}$, $\Vert \vert x \vert \Vert = \sqrt{2\pi^{3}/3}$, $\Vert 1 \Vert = \sqrt{2\pi}$, $\cos\theta = \frac{\pi^{2}}{\sqrt{4\pi^{4}/3}} = \frac{\sqrt{3}}{2}$, $\theta = 30^{\circ}$.

### Resumen

* Una señal periódica tiene período $T$, frecuencia $f = 1/T$ ($\text{Hz}$) y frecuencia angular $\omega = 2\pi f$. Sumas de sinusoides con frecuencias enteras tienen período $1/\text{mcd}$.

* $A\sin(\omega t + \varphi) = a\cos\omega t + b\sin\omega t$ con $a = A\sin\varphi$, $b = A\cos\varphi$: cada frecuencia es un subespacio de dimensión $2$.

* Una señal muestreada es un vector; al refinar, su producto interno es una suma de Riemann de $\langle f, g \rangle = \int_{-\pi}^{\pi} fg\,dx$.

* Con ese producto interno, las funciones tienen norma (energía $\Vert f \Vert^{2} = \int f^{2}$), distancia y ángulo: $x$ y $\sin x$ forman un ángulo de $38.8^{\circ}$.

* **Próxima clase:** la serie de Fourier. ¿Qué notas componen este sonido?