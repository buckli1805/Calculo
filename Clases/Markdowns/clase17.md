# Clase 17: De los datos a la densidad. La integral doble.

**Cálculo para Ciencia de Datos**
Capítulo 4. Integración en varias variables.
Eduardo Cerpa
Instituto de Ingeniería Matemática y Computacional
Facultad de Matemáticas
Pontificia Universidad Católica de Chile
2do semestre 2026

## ¿Dónde estamos?

Hasta ahora:

* **Capítulo 1:** los datos son puntos de $\mathbb{R}^{n}$; distancias, proyecciones, etc.

* **Capítulos 2 y 3:** funciones de varias variables; derivadas para medir cambios y optimizar.

Ahora cambiamos de pregunta. En vez de medir cómo cambia algo, queremos acumular:

> ¿Cuánta "cantidad" hay en una región del plano?

En Ciencia de Datos, la cantidad más importante que acumularemos es la **probabilidad**: qué fracción de los datos cae en una región dada.

## Objetivos de la Clase 17

1. Entender qué es una probabilidad a partir de frecuencias en datos.

2. Pasar de un histograma a una densidad, primero en una variable.

3. Repetir la idea en dos variables: sumas de Riemann e integral doble.

4. Definir una densidad conjunta y calcular probabilidades de regiones.

## La pregunta de la clase

Tenemos la altura y el peso de $N = 1000$ estudiantes (los datos de la Clase 3, ahora con muchas más filas).

| Estudiante | Altura (cm) | Peso (kg) | 
| ----- | ----- | ----- | 
| $1$ | $162.9$ | $61.7$ | 
| $2$ | $172.2$ | $71.8$ | 
| $3$ | $152.9$ | $53.8$ | 
| $\vdots$ | $\vdots$ | $\vdots$ | 
| $1000$ | $169.2$ | $70.3$ | 

**Preguntas naturales:**

* ¿Qué fracción de los estudiantes mide entre $170$ y $180$ cm y pesa entre $60$ y $70$ kg?

* Si llega un estudiante nuevo, ¿qué tan probable es que esté en esa región?

* ¿Y si la región no es un rectángulo? Por ejemplo, podríamos querer saber qué fracción de los estudiantes tiene un índice de masa corporal $\dfrac{\text{peso}}{(\text{altura en metros})^{2}}$ mayor que $25$.

## Primer paso: una sola variable

Olvidemos el peso por un momento. Agrupamos las alturas en intervalos de $\Delta x = 10$ cm y contamos:

| Intervalo $I_{k}$ (cm) | Cantidad $n_{k}$ | Frecuencia relativa $f_{k} = \frac{n_{k}}{N}$ | $\frac{f_{k}}{\Delta x}$ | 
| ----- | ----- | ----- | ----- | 
| $I_{1} = [135, 145)$ | $n_{1} = 5$ | $f_{1} = 0.005$ | $0.0005$ | 
| $I_{2} = [145, 155)$ | $n_{2} = 52$ | $f_{2} = 0.052$ | $0.0052$ | 
| $I_{3} = [155, 165)$ | $n_{3} = 233$ | $f_{3} = 0.233$ | $0.0233$ | 
| $I_{4} = [165, 175)$ | $n_{4} = 408$ | $f_{4} = 0.408$ | $0.0408$ | 
| $I_{5} = [175, 185)$ | $n_{5} = 252$ | $f_{5} = 0.252$ | $0.0252$ | 
| $I_{6} = [185, 195)$ | $n_{6} = 44$ | $f_{6} = 0.044$ | $0.0044$ | 
| $I_{7} = [195, 205)$ | $n_{7} = 6$ | $f_{7} = 0.006$ | $0.0006$ | 
| **Total** | **$1000$** | **$1$** | — | 

La **frecuencia relativa** $f_{k}$ es la fracción de estudiantes en $I_{k}$. Las frecuencias son no negativas y suman $1$.

La cantidad $\dfrac{f_{k}}{\Delta x}$ es la fracción de estudiantes en $I_{k}$ por cada cm. Este número no depende del ancho del intervalo y lo puedo comparar con el caso de intervalos más angostos.

### ¿Qué es una probabilidad?

Imaginemos el experimento: elegimos un estudiante al azar (todos con la misma oportunidad) y medimos su altura. Llamamos:

$$
X = \text{altura del estudiante elegido.}
$$

$X$ es una **variable aleatoria**: un número cuyo valor depende del azar.

La **probabilidad** de que $X$ caiga en el intervalo $I_{k}$ es la fracción de estudiantes que hay en él:

$$
\mathbb{P}(X \in I_{k}) = f_{k} = \frac{n_{k}}{N}.
$$

Por ejemplo, $\mathbb{P}(165 \le X < 175) = 0.408$.

**Propiedades que heredamos de las frecuencias:**

* $0 \le \mathbb{P}(X \in I) \le 1$;

* si $I \cap J = \emptyset$, entonces $\mathbb{P}(X \in I \cup J) = \mathbb{P}(X \in I) + \mathbb{P}(X \in J)$;

* $\sum_{k} \mathbb{P}(X \in I_{k}) = 1$.

### Un problema: la frecuencia depende del ancho del intervalo

Si usamos intervalos de $5$ cm en vez de $10$ cm, cada intervalo tiene aproximadamente la mitad de los datos: las frecuencias se achican y no se pueden comparar.

**Solución:** dividir por el ancho. Definimos la **densidad del histograma**:

$$
h_{k} = \frac{f_{k}}{\Delta x} = \frac{n_{k}}{N\Delta x} \quad \left[\frac{\text{fracción}}{\text{cm}}\right].
$$

Así la altura de cada barra ($h_{k}$) es una densidad y su área es la fracción:

$$
\text{área de la barra} = h_{k}\Delta x = f_{k}.
$$

> En un histograma de densidad, la probabilidad es un **área**.

*(En la diapositiva 9 se ilustra el paso del histograma con* $\Delta x = 10\text{ cm}$ *al histograma refinado con* $\Delta x = 2.5\text{ cm}$*: con más datos y barras más finas, el histograma se parece cada vez más a una curva suave* $p(x)$*, la función de densidad de la altura).*

## Densidad de una variable: definición y ejemplo

### Definición

La fracción de la cantidad en $[a, b]$ es la suma de las áreas de las barras. Cuando $\Delta x \rightarrow 0$, esa suma es una suma de Riemann y converge a una integral:

$$
\sum_{I_{k} \subset [a,b]} h_{k}\Delta x \longrightarrow \int_{a}^{b} p(x)\,dx.
$$

**Definición.** Una función $p:\mathbb{R}\rightarrow\mathbb{R}$ es una **densidad de probabilidad** si:

$$
p(x) \ge 0 \quad \text{para todo } x, \qquad \int_{-\infty}^{\infty} p(x)\,dx = 1.
$$

Decimos que la variable aleatoria $X$ tiene densidad $p$ si:

$$
\mathbb{P}(a \le X \le b) = \int_{a}^{b} p(x)\,dx.
$$

> **Cuidado:** $p(x)$ no es una probabilidad (puede ser mayor que $1$). Es probabilidad por unidad de longitud. De hecho $\mathbb{P}(X = a) = \int_{a}^{a} p = 0$.

### Ejemplo: tiempo de espera

Una micro pasa exactamente cada $10$ minutos y llegamos al paradero sin mirar el reloj. El tiempo de espera $T$ tiene densidad uniforme:

$$
p(t) = \begin{cases} \dfrac{1}{10}, & 0 \le t \le 10, \\ 0, & \text{si no.} \end{cases}
$$

Verificamos: $p \ge 0$ y $\int_{0}^{10} \dfrac{1}{10}\,dt = 1$.

La probabilidad de esperar más de $7$ minutos es un área:

$$
\mathbb{P}(T > 7) = \int_{7}^{10} \frac{1}{10}\,dt = \frac{3}{10}.
$$

## Histograma en 2D y densidad conjunta

### Volvamos a altura y peso: histograma en 2D

Dividimos el plano en celdas de $5\text{ cm} \times 5\text{ kg}$ y contamos cuántos estudiantes caen en cada una. El color indica la cantidad $n_{ij}$. *(En el mapa de calor de la diapositiva 12 se destaca en rojo la región* $[170, 180] \times [60, 70]$ *de nuestra pregunta).*

### Respondiendo la pregunta con el histograma

Las cuatro celdas dentro del rectángulo rojo contienen un total de $200$ estudiantes *(Nota: en la diapositiva 13 el detalle de la suma de las cuatro celdas aparece ilegible en el texto extraído, siendo su total* $200$ *estudiantes).*

La fracción de estudiantes en la región es $200/1000 = 0.20$.

Igual que en 1D, definimos la **densidad del histograma 2D** dividiendo por el área de la celda:

$$
h_{ij} = \frac{n_{ij}}{N\Delta A}, \qquad \Delta A = \Delta x\,\Delta y = 25.
$$

Entonces:

$$
\text{fracción en la región} = \sum_{\text{celdas en la región}} h_{ij}\,\Delta A.
$$

Ahora la probabilidad es un **volumen**: base $\Delta A$, altura $h_{ij}$.

### El histograma de densidad en 3D

Sobre cada celda levantamos una barra de altura $h_{ij} = \dfrac{n_{ij}}{N\Delta A}$. *(La diapositiva 14 muestra el gráfico de barras tridimensional sobre el plano altura-peso con las 4 barras correspondientes a* $[170, 180] \times [60, 70]$ *destacadas en rojo).*

Cada barra es un paralelepípedo de volumen $h_{ij}\Delta A = \dfrac{n_{ij}}{N}$: la fracción de estudiantes en esa celda.

* Volumen de todas las barras $= 1$.

* Volumen de las $4$ barras rojas $= 0.20$: la respuesta a nuestra pregunta.

## De las barras a una superficie y la integral doble

### De las barras a una superficie

Si en vez de barras tenemos una función continua $f(x,y) \ge 0$ sobre un rectángulo $R$ (por ejemplo, la superficie suave a la que se acerca el histograma), la "cantidad" sobre $R$ y bajo el gráfico de $f$ es el **volumen del sólido bajo** $z = f(x,y)$.

En la figura *(diapositiva 15)*, $f(x,y) = \dfrac{3}{2}(x^{2} + y^{2})$ en $R = [0,1]^{2}$.

**Pregunta:** ¿cómo calcular ese volumen?
**Idea:** aproximar el sólido por paralelepípedos.

### Partición de un rectángulo

Hagamos lo mismo con una función cualquiera. Sea $R = [a,b] \times [c,d]$. Lo dividimos mediante:

$$
a = x_{0} < x_{1} < \dots < x_{m} = b, \qquad c = y_{0} < y_{1} < \dots < y_{n} = d.
$$

Cada celda es:

$$
R_{ij} = [x_{i-1}, x_{i}] \times [y_{j-1}, y_{j}], \qquad \Delta A_{ij} = \Delta x_{i}\Delta y_{j}.
$$

El tamaño de la partición $\Vert P \Vert$ es el mayor diámetro de las celdas.

### Suma de Riemann en dos variables

Sea $f: R \rightarrow \mathbb{R}$. Elegimos un punto $(x_{ij}^{*}, y_{ij}^{*})$ en cada celda y formamos:

$$
S(P, f) = \sum_{i=1}^{m} \sum_{j=1}^{n} f(x_{ij}^{*}, y_{ij}^{*})\Delta A_{ij}.
$$

Si $f \ge 0$, cada término es el volumen de un prisma de base $R_{ij}$ y altura $f(x_{ij}^{*}, y_{ij}^{*})$:

$$
\underbrace{f(x_{ij}^{*}, y_{ij}^{*})}_{\text{altura}} \underbrace{\Delta A_{ij}}_{\text{área de la base}}.
$$

**Lectura general:**

$$
\text{cantidad en la celda} \approx \text{densidad en la celda} \times \text{área de la celda}.
$$

El histograma 2D es exactamente una suma de este tipo, con $f = h_{ij}$ constante en cada celda.

### Aproximar el volumen con paralelepípedos

Para $f(x,y) = \dfrac{3}{2}(x^{2} + y^{2})$ en $[0,1]^{2}$, con $k \times k$ celdas y la altura evaluada en el centro de cada celda *(diapositiva 18)*:

* $4 \times 4$ paralelepípedos: $\text{suma} = 0.9844$

* $10 \times 10$ paralelepípedos: $\text{suma} = 0.9975$

* Cada paralelepípedo tiene volumen $f(x_{ij}^{*}, y_{ij}^{*})\Delta A_{ij}$, igual que una barra del histograma.

* Al refinar la partición, las barras se ajustan cada vez mejor a la superficie y la suma se acerca al volumen bajo ella (aquí, $1$).

### Definición de integral doble

**Definición.** Decimos que $f$ es **integrable** en $R$ si las sumas de Riemann tienen un límite cuando $\Vert P \Vert \rightarrow 0$ sin importar cómo elegimos los puntos $(x_{ij}^{*}, y_{ij}^{*})$. Ese límite es la **integral doble**:

$$
\iint_{R} f(x,y)\,dA = \lim_{\Vert P \Vert \rightarrow 0} \sum_{i,j} f(x_{ij}^{*}, y_{ij}^{*})\Delta A_{ij}.
$$

**Teorema.** Si $f$ es continua en el rectángulo cerrado $R$, entonces $f$ es integrable en $R$.

> **Observación:** la integral doble no se define como dos integrales de una variable seguidas. Que se pueda calcular así es un teorema (Fubini), que veremos la próxima clase.

## Tres lecturas de la misma integral y Resumen

### Tres lecturas de la misma integral

| Si $f$ es... | $\iint_{R} f\,dA$ es... | Ejemplo | 
| ----- | ----- | ----- | 
| una altura ($f \ge 0$) | un volumen | volumen bajo una superficie | 
| una densidad de masa | una masa | lámina de densidad variable | 
| una densidad de probabilidad | una probabilidad | fracción de estudiantes | 

Otros ejemplos de densidades en el plano: población por $\text{km}^{2}$, lluvia por $\text{m}^{2}$, concentración de un contaminante, intensidad de una imagen (cada píxel es una celda).

$$
\text{integrar} = \text{sumar } (\text{densidad local} \times \text{área local})
$$

### Resumen

* $\text{Probabilidad} = \text{fracción}$ (de los datos, o de un modelo para datos futuros).

* Un histograma de densidad divide la frecuencia por el ancho (1D) o el área (2D): la probabilidad pasa a ser un área o un volumen.

* Al refinar, las sumas de barras son sumas de Riemann y convergen a integrales.

* La integral doble es el límite de $\sum f(x_{ij}^{*}, y_{ij}^{*})\Delta A_{ij}$; las funciones continuas en rectángulos son integrables.