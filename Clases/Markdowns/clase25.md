# Clase 25: Energía, teorema de Parseval y muestreo.

**Cálculo para Ciencia de Datos**
Capítulo 5. Análisis de Fourier.
Eduardo Cerpa
Instituto de Ingeniería Matemática y Computacional
Facultad de Matemáticas
Pontificia Universidad Católica de Chile
2do semestre 2026

## En la clase anterior

Para $f$ de período $2\pi$, su serie de Fourier es:

$$
f(x) \sim a_{0} + \sum_{k \ge 1} (a_{k}\cos kx + b_{k}\sin kx),
$$

$$
a_{0} = \frac{1}{2\pi}\int_{-\pi}^{\pi} f, \qquad a_{k} = \frac{1}{\pi}\int_{-\pi}^{\pi} f\cos kx, \qquad b_{k} = \frac{1}{\pi}\int_{-\pi}^{\pi} f\sin kx.
$$

* $\{1, \cos kx, \sin kx\}$ es ortogonal con $\Vert 1 \Vert^{2} = 2\pi$, $\Vert \cos kx \Vert^{2} = \Vert \sin kx \Vert^{2} = \pi$.

* La suma parcial $S_{n}f$ es la proyección de $f$ sobre los polinomios trigonométricos de orden $n$: la mejor aproximación en mínimos cuadrados.

* Amplitud del armónico $k$: $A_{k} = \sqrt{a_{k}^{2} + b_{k}^{2}}$. Saltos: $A_{k} \sim 1/k$; esquinas: $A_{k} \sim 1/k^{2}$.

* Onda cuadrada: $b_{k} = \frac{4}{\pi k}$ ($k$ impar). Diente de sierra $x$: $b_{k} = \frac{2(-1)^{k+1}}{k}$. $\vert x \vert$: $a_{0} = \frac{\pi}{2}$, $a_{k} = -\frac{4}{\pi k^{2}}$ ($k$ impar).

## Objetivos de la Clase 25

1. Definir la energía (potencia media) de una señal y enunciar el teorema de Parseval: la energía de una señal es la suma de las energías de sus armónicos.

2. Medir el error de truncar una serie como energía descartada, y relacionar la suavidad de una señal con el número de términos necesarios.

3. Demostrar que, para guardar $m$ armónicos, lo óptimo es conservar los $m$ más grandes.

4. Describir el muestreo de una señal y el fenómeno de aliasing.

## Energía y teorema de Parseval

### La pregunta de la clase

Un sensor registra una señal $f$. En vez de guardar $f$, guardamos sólo los coeficientes de $S_{n}f$ (unos pocos números).

> **¿Cuánta energía se pierde? ¿Qué $n$ necesito para conservar el $99\%$?**

*(En la diapositiva 5 se comparan las aproximaciones* $S_{5}$ *para la onda cuadrada, donde se pierde* $6.7\%$ *de la energía, y para* $\vert x \vert$*, donde se pierde* $0.07\%$ *sin contar la media).*

Con el mismo $n = 5$, la onda cuadrada pierde mucho más que $\vert x \vert$. Sus coeficientes lo anuncian:

$$
\text{cuadrada: } A_{k} = \frac{4}{\pi k} \quad (k = 21: 0.061), \qquad \vert x \vert: A_{k} = \frac{4}{\pi k^{2}} \quad (k = 21: 0.0029).
$$

Hoy lo cuantificaremos con un teorema: el de Parseval.

### De Pitágoras a Parseval

En $\mathbb{R}^{d}$: si $u_{1}, \dots, u_{d}$ son ortogonales y $x = \sum_{j} \alpha_{j}u_{j}$, Pitágoras da $\Vert x \Vert^{2} = \sum_{j} \alpha_{j}^{2}\Vert u_{j} \Vert^{2}$. Y al proyectar:

$$
\Vert x \Vert^{2} = \Vert \text{proyección} \Vert^{2} + \Vert \text{error} \Vert^{2}.
$$

Ahora: $S_{n}f = a_{0} + \sum_{k \le n} (a_{k}\cos kx + b_{k}\sin kx)$ es una combinación de funciones ortogonales, con $\Vert 1 \Vert^{2} = 2\pi$ y $\Vert \cos kx \Vert^{2} = \Vert \sin kx \Vert^{2} = \pi$. Entonces:

$$
\Vert S_{n}f \Vert^{2} = 2\pi a_{0}^{2} + \pi\sum_{k=1}^{n} (a_{k}^{2} + b_{k}^{2}).
$$

Como $S_{n}f$ es la proyección de $f$, el error $f - S_{n}f$ es ortogonal a $S_{n}f$ y Pitágoras da:

$$
\frac{1}{2\pi}\Vert f \Vert^{2} = a_{0}^{2} + \frac{1}{2}\sum_{k=1}^{n} (a_{k}^{2} + b_{k}^{2}) + \frac{1}{2\pi}\Vert f - S_{n}f \Vert^{2}.
$$

En particular (**desigualdad de Bessel**): $a_{0}^{2} + \frac{1}{2}\sum_{k \le n} (a_{k}^{2} + b_{k}^{2}) \le \frac{1}{2\pi}\int f^{2}$ para todo $n$. La pregunta es si el error tiende a $0$.

### Teorema de Parseval

**Teorema (Parseval).** Sea $f$ de período $2\pi$, continua a trozos en $[-\pi, \pi]$. Entonces $\Vert f - S_{n}f \Vert \rightarrow 0$ cuando $n \rightarrow \infty$, y:

$$
\frac{1}{2\pi}\int_{-\pi}^{\pi} f(x)^{2}\,dx = a_{0}^{2} + \frac{1}{2}\sum_{k=1}^{\infty} (a_{k}^{2} + b_{k}^{2}) = a_{0}^{2} + \sum_{k=1}^{\infty} \frac{A_{k}^{2}}{2}.
$$

*(Sin demostración de la convergencia* $\Vert f - S_{n}f \Vert \rightarrow 0$*; el resto es Pitágoras.)*

**Lectura física:** $\frac{1}{2\pi}\int f^{2}$ es la **potencia media** de la señal (energía por unidad de tiempo en un período). Parseval dice:

> **potencia de la señal $=$ suma de las potencias de sus armónicos.**

El armónico $A_{k}\sin(kx + \varphi)$ aporta $\frac{1}{2}A_{k}^{2}$, sin importar la fase; la componente constante aporta $a_{0}^{2}$.

**Período $T$ cualquiera:** lo mismo con $\frac{1}{T}\int_{0}^{T} f^{2}\,dt$.

### Verificación con la señal La

Volvamos al ejemplo de la nota musical (fundamental $220\text{ Hz}$, período $T = \frac{1}{220}\text{ s}$):

$$
f(t) = 1.0\sin(2\pi\,220t) + 0.5\sin(2\pi\,440t) + 0.25\sin(2\pi\,660t).
$$

| armónico | frecuencia | $A_{k} = b_{k}$ | potencia $\frac{1}{2}A_{k}^{2}$ | fracción | 
| ----- | ----- | ----- | ----- | ----- | 
| $k = 1$ | $220\text{ Hz}$ | $1$ | $0.5$ | $76.2\%$ | 
| $k = 2$ | $440\text{ Hz}$ | $0.5$ | $0.125$ | $19.0\%$ | 
| $k = 3$ | $660\text{ Hz}$ | $0.25$ | $0.03125$ | $4.8\%$ | 
| **total** |  |  | **$0.65625$** | **$100\%$** | 

Parseval: $\frac{1}{T}\int_{0}^{T} f^{2}\,dt = 0.65625$, sin calcular ninguna integral. El primer armónico concentra las tres cuartas partes de la potencia.

## Truncamiento y compresión de armónicos

### Error de truncar = energía descartada

Restando la identidad de Pitágoras de Parseval:

$$
\frac{1}{2\pi}\int_{-\pi}^{\pi} (f - S_{n}f)^{2}\,dx = \frac{1}{2}\sum_{k > n} (a_{k}^{2} + b_{k}^{2}).
$$

El error cuadrático medio de guardar $S_{n}f$ en vez de $f$ es exactamente la energía de los armónicos que no guardamos.

* **Ejemplo (onda cuadrada**, energía total $1$, $b_{k} = \frac{4}{\pi k}$ para $k$ impar**):**

  $$
  \frac{1}{2\pi}\int (f - S_{1}f)^{2} = 1 - \frac{1}{2} \cdot \frac{16}{\pi^{2}} = 1 - \frac{8}{\pi^{2}} \approx 0.189, \qquad \frac{1}{2\pi}\int (f - S_{3}f)^{2} = 1 - \frac{8}{\pi^{2}}\left(1 + \frac{1}{9}\right) \approx 0.099.
  $$

* **Ejemplo (diente de sierra**, $b_{k} = \frac{2(-1)^{k+1}}{k}$, $n = 10$**):** energía total $\frac{1}{2\pi}\int x^{2} = \frac{\pi^{2}}{3} \approx 3.290$; descartada $\frac{1}{2}\sum_{k > 10} \frac{4}{k^{2}} \approx 0.190$, es decir $5.8\%$.

> No hace falta conocer $f$ para medir el error: basta con los coeficientes.

### Una aplicación clásica: sumas de series

* **Diente de sierra** $f(x) = x$: $b_{k}^{2} = \frac{4}{k^{2}}$ y $\frac{1}{2\pi}\int_{-\pi}^{\pi} x^{2}\,dx = \frac{\pi^{2}}{3}$. Parseval:

  $$
  \frac{1}{2}\sum_{k=1}^{\infty} \frac{4}{k^{2}} = \frac{\pi^{2}}{3} \implies \sum_{k=1}^{\infty} \frac{1}{k^{2}} = \frac{\pi^{2}}{6}.
  $$

* **Onda cuadrada:** $b_{k}^{2} = \frac{16}{\pi^{2}k^{2}}$ ($k$ impar) y $\frac{1}{2\pi}\int f^{2} = 1$:

  $$
  \frac{1}{2} \cdot \frac{16}{\pi^{2}}\sum_{k \text{ impar}} \frac{1}{k^{2}} = 1 \implies 1 + \frac{1}{9} + \frac{1}{25} + \frac{1}{49} + \cdots = \frac{\pi^{2}}{8}.
  $$

| sumas parciales hasta $k =$ | $10$ | $100$ | $1000$ | límite | 
| ----- | ----- | ----- | ----- | ----- | 
| $\sum 1/k^{2}$ | $1.5498$ | $1.6350$ | $1.6439$ | $\pi^{2}/6 = 1.6449$ | 
| $\sum_{\text{impar}} 1/k^{2}$ | $1.1839$ | $1.2287$ | $1.2332$ | $\pi^{2}/8 = 1.2337$ | 

La lentitud de estas sumas es la lentitud con que $S_{n}f$ captura la energía de una señal con saltos.

### Un ejemplo muy suave

La función $f(x) = \frac{3}{5 - 4\cos x}$ es infinitamente derivable y periódica (perfil típico de un pulso suave). Se puede comprobar que su serie es:

$$
f(x) = 1 + \sum_{k \ge 1} \frac{2}{2^{k}}\cos kx, \qquad a_{0} = 1, \quad a_{k} = 2^{1-k}, \quad b_{k} = 0.
$$

Decaimiento geométrico: cada coeficiente es la mitad del anterior, y la energía de la cola es:

$$
\frac{1}{2}\sum_{k > n} a_{k}^{2} = \frac{1}{2}\sum_{k > n} 4 \cdot 4^{-k} = \frac{2}{3}4^{-n}.
$$

Cada armónico adicional divide el error por $4$.

**Caso extremo:** una sinusoide pura, $\sin(5x)$, tiene sólo $b_{5} \neq 0$: con $n = 5$ el error es exactamente $0$. La señal La es igual: tres armónicos y nada más.

### ¿Cuántos términos para el $99\%$ de la energía?

Orden mínimo $n$ de $S_{n}$ para capturar una fracción de la energía de $f - a_{0}$ (calculado con Parseval y verificado en Python):

| señal | $A_{k}$ | $90\%$ | $99\%$ | $99.9\%$ | $99.99\%$ | 
| ----- | ----- | ----- | ----- | ----- | ----- | 
| onda cuadrada (salto) | $\frac{4}{\pi k}$, $k$ impar | $3$ | $41$ | $405$ | $4053$ | 
| diente de sierra (salto) | $\frac{2}{k}$ | $6$ | $61$ | $608$ | $6079$ | 
| $\vert x \vert$ centrada (quiebre) | $\frac{4}{\pi k^{2}}$, $k$ impar | $1$ | $3$ | $5$ | $11$ | 
| $\frac{3}{5 - 4\cos x}$ centrada (suave) | $2^{1-k}$ | $2$ | $4$ | $5$ | $7$ | 

* Con saltos, cada cifra adicional de precisión cuesta multiplicar $n$ por $10$ ($\text{cola} \sim \frac{1}{n}$).

* Con un quiebre, cuesta multiplicar $n$ por $10^{1/3} \approx 2.15$ ($\text{cola} \sim \frac{1}{n^{3}}$).

* Con una función suave, cuesta sumar un par de términos ($\text{cola} \sim 4^{-n}$).

**Respuesta a la pregunta inicial:** la onda cuadrada necesita muchos más términos que $\vert x \vert$ porque tiene saltos: su energía está repartida en muchas frecuencias altas.

### Guardar pocos armónicos: ¿cuáles?

Si sólo podemos guardar $m$ armónicos, ¿conviene guardar los de frecuencias más bajas? Llamemos $E_{k} = \frac{1}{2}(a_{k}^{2} + b_{k}^{2})$ a la energía del armónico $k$.

**Teorema (mejor aproximación con $m$ armónicos).** Entre todas las aproximaciones $g(x) = a_{0} + \sum_{k \in S} (\alpha_{k}\cos kx + \beta_{k}\sin kx)$ que usan un conjunto $S$ de $m$ frecuencias, el menor error $\frac{1}{2\pi}\Vert f - g \Vert^{2}$ se obtiene:

1. con $\alpha_{k} = a_{k}$, $\beta_{k} = b_{k}$ (los coeficientes de Fourier), y

2. eligiendo como $S$ las $m$ frecuencias de **mayor energía** $E_{k}$.

El error es la energía descartada: $\frac{1}{2\pi}\Vert f - g \Vert^{2} = \sum_{k \notin S} E_{k}$.

**Demostración.** $f - g$ tiene coeficientes $a_{k} - \alpha_{k}, b_{k} - \beta_{k}$ ($k \in S$) y $a_{k}, b_{k}$ ($k \notin S$). Por Parseval:

$$
\frac{1}{2\pi}\Vert f - g \Vert^{2} = \frac{1}{2}\sum_{k \in S} \underbrace{\left((a_{k} - \alpha_{k})^{2} + (b_{k} - \beta_{k})^{2}\right)}_{\ge 0, \; = 0 \iff \alpha_{k} = a_{k}, \; \beta_{k} = b_{k}} + \sum_{k \notin S} E_{k}.
$$

Con el primer sumando en $0$, queda minimizar $\sum_{k \notin S} E_{k}$: hay que descartar las energías más pequeñas.

### Las primeras $m$ no siempre son las mejores

$$
f(x) = 0.2\sin x + 3\cos 5x + 1.5\sin 9x + 0.1\cos 12x
$$

| frecuencia $k$ | $1$ | $5$ | $9$ | $12$ | 
| ----- | ----- | ----- | ----- | ----- | 
| amplitud $A_{k}$ | $0.2$ | $3$ | $1.5$ | $0.1$ | 
| energía $E_{k} = \frac{1}{2}A_{k}^{2}$ | $0.02$ | $4.5$ | $1.125$ | $0.005$ | 

Energía total: $5.65$. Guardamos $m = 2$ armónicos:

* **Las frecuencias más bajas ($k = 1, 5$):** se pierde $1.125 + 0.005 = 1.13$; error relativo $\sqrt{1.13/5.65} \approx 0.45$.

* **Los más grandes ($k = 5, 9$):** se pierde $0.02 + 0.005 = 0.025$; error relativo $\sqrt{0.025/5.65} \approx 0.067$.

El precio: además de los coeficientes hay que guardar qué frecuencias se eligieron (los índices $5$ y $9$). Esta idea es la base del almacenamiento de señales.

## Muestreo y aliasing

### De funciones a muestras

Un micrófono conectado a un conversor análogo-digital (ADC) no guarda la función $s(t)$: guarda sus valores en instantes equiespaciados. *(En la diapositiva 15 se muestran los primeros* $5\text{ ms}$ *de nuestra nota La3,* $s(t) = \sin(2\pi\,220t) + 0.5\sin(2\pi\,440t) + 0.25\sin(2\pi\,660t)$*: 40 muestras).*

* ¿Se pierde información al muestrear? ¿Cada cuánto hay que medir?

* ¿Cómo calculo los coeficientes de Fourier de un vector?

### Muestreo: definiciones

Medimos la señal cada $\Delta t$ segundos, empezando en $t = 0$:

$$
s_{n} = s(n\,\Delta t), \qquad n = 0, 1, \dots, N - 1, \qquad f_{s} = \frac{1}{\Delta t} \quad [\text{Hz}].
$$

$f_{s}$ es la **frecuencia de muestreo** (muestras por segundo). Si medimos durante $T$ segundos, $N = f_{s}T$.

**Nuestra señal:** $f_{s} = 8000\text{ Hz}$, $\Delta t = 0.125\text{ ms}$, $T = 1\text{ s}$, $N = 8000$. La señal es un vector de $\mathbb{R}^{8000}$.

| Aplicación | $f_{s}$ | $\Delta t$ | 
| ----- | ----- | ----- | 
| Telefonía (voz) | $8000\text{ Hz}$ | $0.125\text{ ms}$ | 
| Audio CD | $44\,100\text{ Hz}$ | $\approx 0.023\text{ ms}$ | 
| Electrocardiograma (ECG) | $250\text{–}500\text{ Hz}$ | $2\text{–}4\text{ ms}$ | 
| Video de cine | $24\text{ cuadros/s}$ | $\approx 42\text{ ms}$ | 
| Estación meteorológica | $1\text{ por hora}$ | $3600\text{ s}$ | 

### Un experimento: dos notas que no se pueden distinguir

Con $f_{s} = 8000\text{ Hz}$ muestreamos dos cosenos, uno de $220\text{ Hz}$ y otro de $7780\text{ Hz}$:

$$
\cos\left(2\pi \cdot 7780\frac{n}{8000}\right) = \cos\left(2\pi n - 2\pi \cdot 220\frac{n}{8000}\right) = \cos\left(2\pi \cdot 220\frac{n}{8000}\right),
$$

pues $7780 = 8000 - 220$, el coseno tiene período $2\pi$ y es par. ¡Todas las muestras coinciden!

Con senos ocurre lo mismo, salvo el signo (fase invertida), porque el seno es impar:

$$
\sin\left(2\pi \cdot 7780\frac{n}{8000}\right) = -\sin\left(2\pi \cdot 220\frac{n}{8000}\right).
$$

Mirando sólo el vector $(s_{0}, \dots, s_{N-1})$ es imposible saber si se grabó un La3 de $220\text{ Hz}$ o un pitido agudo de $7780\text{ Hz}$. Este fenómeno se llama **aliasing** (la frecuencia alta se disfraza, toma un alias).

> Verificado numéricamente: la diferencia máxima en las $8000$ muestras es $\approx 10^{-11}$ (error de redondeo).

### Aliasing: la figura

*(En la diapositiva 18 se muestra que en* $2\text{ ms}$ *el coseno rápido* $\cos(2\pi \cdot 7780\,t)$ *completa* $15.6$ *oscilaciones y el lento* $\cos(2\pi \cdot 220\,t)$ *menos de media; sin embargo, las* $17$ *muestras caen exactamente sobre ambas curvas).* El coseno rápido oscila casi una vez completa entre dos muestras: el muestreo es demasiado lento para verlo.

### ¿Qué frecuencias se confunden?

**Proposición.** Si $f_{s} = 1/\Delta t$, las frecuencias $f$, $f + mf_{s}$ ($m \in \mathbb{Z}$) y $mf_{s} - f$ dan las mismas muestras de un coseno:

$$
\cos(2\pi(f + mf_{s})n\Delta t) = \cos(2\pi fn\Delta t + 2\pi mn) = \cos(2\pi fn\Delta t).
$$

La **frecuencia aparente** es la única de ellas en $[0, f_{s}/2]$: se obtiene restando el múltiplo de $f_{s}$ más cercano y tomando valor absoluto.

Con $f_{s} = 8000\text{ Hz}$, los puntos $2000, 6000$ y $10\,000\text{ Hz}$ se ven todos como $2000\text{ Hz}$: $\vert 6000 - 8000 \vert = \vert 10\,000 - 8000 \vert = 2000$. Igual, $7780 \mapsto \vert 7780 - 8000 \vert = 220$. La gráfica se pliega en $f_{s}/2$: toda frecuencia mayor que $f_{s}/2$ se refleja en una frecuencia menor.

> La frecuencia aparente es la que veremos en los datos y en su espectro; si es distinta de la real, el muestreo nos engañó.

### Aliasing en la vida diaria

* **La rueda de la carreta.** En una película ($f_{s} = 24\text{ cuadros/s}$), una rueda con un rayo marcado gira a $23\text{ vueltas/s}$. Entre cuadros avanza $\frac{23}{24}$ de vuelta, que se ve igual que retroceder $\frac{1}{24}$: en pantalla la rueda gira hacia atrás a $23 - 24 = -1\text{ vuelta/s}$. Con $12$ rayos iguales el patrón se repite cada $\frac{1}{12}$ de vuelta y el efecto aparece ya a velocidades bajas.

* **Temperatura.** Si se mide la temperatura una vez al día, siempre a mediodía ($f_{s} = 1/\text{día}$), el ciclo diario ($f = 1/\text{día}$) tiene frecuencia aparente $f - f_{s} = 0$: se ve como una constante y el ciclo día/noche desaparece de los datos.

> Muestrear lento convierte frecuencias altas en frecuencias bajas falsas.

## Ejercicios y Resumen

### Ejercicios: Parseval y compresión

1. Una vibración medida en un motor es $g(x) = 2\cos 3x - 4\sin 3x$. ¿Cuál es la amplitud $A_{3}$? ¿Cuál es su potencia media $\frac{1}{2\pi}\int g^{2}$?

2. Un sensor de temperatura registra (en $^{\circ}\text{C}$, período de un día) $f(t) = 3 + 2\cos\left(\frac{2\pi t}{24}\right) + \sin\left(\frac{4\pi t}{24}\right)$. Calcule $\frac{1}{24}\int_{0}^{24} f^{2}\,dt$ con Parseval. ¿Qué fracción de la potencia corresponde a las oscilaciones?

3. Para la onda cuadrada, ¿qué fracción de la energía pierde $S_{5}f$?

4. Aplique Parseval a $f(x) = \vert x \vert$ ($a_{0} = \frac{\pi}{2}$, $a_{k} = -\frac{4}{\pi k^{2}}$ para $k$ impar) para obtener $\sum_{k \text{ impar}} \frac{1}{k^{4}}$, y deduzca $\sum_{k \ge 1} \frac{1}{k^{4}}$.

5. Sea $f(x) = \frac{3}{5 - 4\cos x} = 1 + \sum_{k \ge 1} 2^{1-k}\cos kx$. (a) Calcule $\frac{1}{2\pi}\int_{-\pi}^{\pi} f^{2}\,dx$ sin integrar. (b) ¿Qué $n$ mínimo hace que $S_{n}f$ capture el $99.99\%$ de la energía de $f - a_{0}$?

6. Una señal tiene amplitudes $A_{1} = 0.6$, $A_{2} = 2$, $A_{4} = 0.2$, $A_{7} = 1.2$ y las demás nulas. Si se guardan $2$ armónicos, ¿cuáles? ¿Qué error relativo se comete?

#### Respuestas

1. $A_{3} = \sqrt{4 + 16} = \sqrt{20}$; potencia $\frac{1}{2} \cdot 20 = 10$.

2. $9 + \frac{1}{2}(4 + 1) = 11.5$; fracción $\frac{2.5}{11.5} \approx 21.7\%$.

3. $1 - \frac{8}{\pi^{2}}\left(1 + \frac{1}{9} + \frac{1}{25}\right) \approx 0.067$, es decir $6.7\%$.

4. $\frac{\pi^{2}}{3} = \frac{\pi^{2}}{4} + \frac{8}{\pi^{2}}S$ con $S = \sum_{\text{impar}} \frac{1}{k^{4}}$, luego $S = \frac{\pi^{4}}{96}$. Los pares suman $\frac{1}{16}$ del total: $\sum_{k \ge 1} \frac{1}{k^{4}} = \frac{16}{15}S = \frac{\pi^{4}}{90}$.

5. (a) $a_{0}^{2} + \frac{1}{2}\sum_{k \ge 1} a_{k}^{2} = 1 + \frac{1}{2}\sum_{k \ge 1} 4^{1-k} = 1 + \frac{1}{2} \cdot \frac{4}{3} = \frac{5}{3}$. (b) Fracción perdida $4^{-n} \le 10^{-4}$: $n = 7$.

6. Los armónicos $2$ y $7$. Energía total $\frac{1}{2}(0.36 + 4 + 0.04 + 1.44) = 2.92$; descartada $\frac{1}{2}(0.36 + 0.04) = 0.2$; error relativo $\sqrt{0.2/2.92} \approx 0.26$.

### Ejercicios: muestreo y aliasing

1. Con $f_{s} = 1000\text{ Hz}$, ¿hay aliasing para sinusoides de $450, 700, 1300$ y $2000\text{ Hz}$? En cada caso dé la frecuencia aparente.

2. Un ECG se muestrea a $f_{s} = 250\text{ Hz}$ y hay interferencia muscular de $300\text{ Hz}$. ¿En qué frecuencia aparece? ¿Por qué es especialmente molesto en Chile, donde la red eléctrica es de $50\text{ Hz}$?

3. Se mide la temperatura cada $25$ horas. ¿Con qué período aparente se ve el ciclo diario?

4. Una rueda con un solo rayo marcado gira a $26\text{ vueltas/s}$ y se filma a $24\text{ cuadros/s}$. ¿Cómo se ve en pantalla?

#### Respuestas

1. $f_{s}/2 = 500\text{ Hz}$. $450\text{ Hz}$: sin aliasing. $700 \mapsto \vert 700 - 1000 \vert = 300\text{ Hz}$. $1300 \mapsto \vert 1300 - 1000 \vert = 300\text{ Hz}$. $2000 \mapsto 0\text{ Hz}$ (parece constante).

2. $\vert 300 - 250 \vert = 50\text{ Hz}$: se confunde con la interferencia de la red eléctrica, que ya está en $50\text{ Hz}$.

3. $f = \frac{1}{24}$, $f_{s} = \frac{1}{25}$ (por hora): $f - f_{s} = \frac{1}{600}$. Período aparente $600\text{ h} = 25\text{ días}$.

4. $26 - 24 = 2$: parece girar hacia adelante a $2\text{ vueltas/s}$.

### Resumen

* **Parseval (Pitágoras en dimensión infinita):**

  $$
  \frac{1}{2\pi}\int_{-\pi}^{\pi} f^{2} = a_{0}^{2} + \frac{1}{2}\sum_{k \ge 1} (a_{k}^{2} + b_{k}^{2}), \qquad \frac{1}{2\pi}\int_{-\pi}^{\pi} (f - S_{n}f)^{2} = \frac{1}{2}\sum_{k > n} (a_{k}^{2} + b_{k}^{2}).
  $$

  Cada armónico aporta $\frac{1}{2}A_{k}^{2}$ a la potencia.

* Saltos: $A_{k} \sim 1/k$, muchos términos; señales suaves: pocos términos.

* Con $m$ armónicos, lo óptimo es guardar los de mayor energía; el error es la energía descartada.

* **Muestrear:** $s_{n} = s(n\Delta t)$, $f_{s} = 1/\Delta t$. **Aliasing:** $f$ y $f \pm mf_{s}$ dan las mismas muestras; las frecuencias sobre $f_{s}/2$ se pliegan ($7780\text{ Hz} \rightarrow 220\text{ Hz}$ con $f_{s} = 8000$).

* **Próxima clase:** números complejos, el lenguaje de la parte discreta.