# Clase 19: Cambio de variables y coordenadas polares. La campana de Gauss.

**Cálculo para Ciencia de Datos**
Capítulo 4. Integración en varias variables.
Eduardo Cerpa
Instituto de Ingeniería Matemática y Computacional
Facultad de Matemáticas
Pontificia Universidad Católica de Chile
2do semestre 2026

## En la clase anterior

* **Teorema de Fubini:** si $f$ es continua en $R = [a,b] \times [c,d]$,
  $$
  \iint_{R} f\,dA = \int_{a}^{b}\int_{c}^{d} f(x,y)\,dy\,dx = \int_{c}^{d}\int_{a}^{b} f(x,y)\,dx\,dy.
  $$

* Regiones tipo I ($g_{1}(x) \le y \le g_{2}(x)$) y tipo II ($h_{1}(y) \le x \le h_{2}(y)$); a veces conviene cambiar el orden de integración.

* **Densidad marginal:** si $(X, Y)$ tiene densidad conjunta $p(x,y)$, la altura $X$ sola tiene densidad marginal:
  $$
  p_{X}(x) = \int_{-\infty}^{\infty} p(x,y)\,dy.
  $$

## Objetivos de la Clase 19

1. Entender por qué al cambiar de coordenadas cambia el elemento de área: $dA = r\,dr\,d\theta$.

2. Calcular integrales dobles sobre discos, coronas y sectores usando coordenadas polares.

3. Definir integrales impropias en $\mathbb{R}^{2}$ y calcular $\int_{-\infty}^{\infty} e^{-x^{2}}\,dx = \sqrt{\pi}$.

4. Construir la densidad normal (campana de Gauss) en 1D y 2D, y comparar sus predicciones con los datos.

## Pregunta de datos y el obstáculo de la integral Gaussiana

### Pregunta de datos: ¿todas las campanas son la misma?

*(En la diapositiva 5 se muestran dos gráficos: a la izquierda, el histograma de densidad de la altura en cm; a la derecha, los histogramas superpuestos de altura y peso estandarizados con* $z = (x - \bar{x})/\sigma$ *junto a la curva roja* $C\,e^{-z^{2}/2}$*).*

Tras estandarizar, alturas y pesos (y muchísimos otros datos) se parecen a una misma curva:

$$
p(z) = C\,e^{-z^{2}/2}.
$$

¿Cuánto debe valer $C$ para que $p$ sea una densidad?

### Un obstáculo: una integral sin primitiva

Necesitamos:

$$
\int_{-\infty}^{\infty} C\,e^{-z^{2}/2}\,dz = 1.
$$

Con el cambio $z = \sqrt{2}x$ ($dz = \sqrt{2}\,dx$):

$$
\int_{-\infty}^{\infty} e^{-z^{2}/2}\,dz = \sqrt{2}\int_{-\infty}^{\infty} e^{-x^{2}}\,dx = \sqrt{2}I, \qquad I := \int_{-\infty}^{\infty} e^{-x^{2}}\,dx.
$$

**Problema:** $e^{-x^{2}}$ no tiene primitiva elemental (es un teorema: ninguna combinación de polinomios, exponenciales, logaritmos, raíces y funciones trigonométricas tiene derivada $e^{-x^{2}}$). El Teorema Fundamental del Cálculo no sirve directamente.

**El truco (Gauss, Poisson):** calcular $I^{2}$ en vez de $I$:

$$
I^{2} = \left(\int_{-\infty}^{\infty} e^{-x^{2}}\,dx\right)\left(\int_{-\infty}^{\infty} e^{-y^{2}}\,dy\right) = \iint_{\mathbb{R}^{2}} e^{-(x^{2} + y^{2})}\,dA.
$$

* Una integral de una variable difícil se convierte en una integral doble.

* El integrando depende solo de $x^{2} + y^{2}$, la distancia al origen al cuadrado: tiene simetría circular.

**Idea:** usar coordenadas adaptadas a círculos, las **coordenadas polares**.

## Coordenadas polares

### Definición de coordenadas polares

Un punto $(x,y) \neq (0,0)$ queda determinado por:

* su distancia al origen $r > 0$,

* el ángulo $\theta$ con el eje $x$ positivo.

$$
x = r\cos\theta, \qquad y = r\sin\theta
$$

y recíprocamente:

$$
r = \sqrt{x^{2} + y^{2}}, \qquad \tan\theta = \frac{y}{x}.
$$

En particular $x^{2} + y^{2} = r^{2}$. Rangos usuales: $r \ge 0$, $0 \le \theta \le 2\pi$.

Los círculos centrados en el origen son $r = \text{constante}$; los rayos que salen del origen son $\theta = \text{constante}$.

### Regiones circulares en cartesianas: incómodo

Sea $D_{R} = \{(x,y) : x^{2} + y^{2} \le R^{2}\}$ el disco de radio $R$. Con Fubini (Clase 18), como región tipo I:

$$
\iint_{D_{R}} f\,dA = \int_{-R}^{R}\int_{-\sqrt{R^{2}-x^{2}}}^{\sqrt{R^{2}-x^{2}}} f(x,y)\,dy\,dx.
$$

Aparecen raíces en los límites. Peor aún, la corona:

$$
A = \{(x,y) : 1 \le x^{2} + y^{2} \le 4\}
$$

no es de tipo I ni de tipo II: hay que partirla en cuatro pedazos. En polares:

$$
1 \le r \le 2, \qquad 0 \le \theta \le 2\pi.
$$

> En polares, el disco y la corona son rectángulos en el plano $(r, \theta)$.

### ¿Por qué no basta sustituir?

Tentación: reemplazar $x = r\cos\theta$, $y = r\sin\theta$ y escribir $dx\,dy = dr\,d\theta$. Probemos con el área del disco $D_{R}$ (integrando $f = 1$):

$$
\int_{0}^{2\pi}\int_{0}^{R} 1\,dr\,d\theta = 2\pi R \neq \pi R^{2}.
$$

¡Incluso las unidades están mal! $2\pi R$ es una longitud, no un área.

**Diagnóstico:** en el plano $(r, \theta)$ un rectangulito tiene área $\Delta r\,\Delta\theta$, pero su imagen en el plano $(x, y)$ no tiene la misma área. Los rectangulitos lejos del origen se estiran. Al cambiar de variables cambian el integrando, la región y el elemento de área.

Recuerde la Clase 17: integrar es sumar $\text{densidad local} \times \text{área local}$. Si medimos mal el área local, la suma sale mal.

### El elemento de área en polares: geometría

El "rectángulo polar" $r \le \cdot \le r + \Delta r$, $\theta \le \cdot \le \theta + \Delta\theta$ es casi un rectángulo de lados:

* $\Delta r$ (en dirección radial),

* $r\Delta\theta$ (longitud de arco).

Su área exacta es (diferencia de dos sectores circulares):

$$
\frac{1}{2}\left((r + \Delta r)^{2} - r^{2}\right)\Delta\theta = r\,\Delta r\,\Delta\theta + \frac{1}{2}(\Delta r)^{2}\Delta\theta.
$$

El último término es despreciable frente al primero cuando $\Delta r \rightarrow 0$. Por lo tanto:

$$
dA = r\,dr\,d\theta.
$$

> El factor $r$ dice: lejos del origen, la misma variación de $\theta$ barre más área.

### Teorema: cambio a coordenadas polares

**Teorema.** Sea $D$ una región polar:

$$
D = \{(r\cos\theta, r\sin\theta) : \alpha \le \theta \le \beta, \; r_{1}(\theta) \le r \le r_{2}(\theta)\}
$$

con $0 \le \beta - \alpha \le 2\pi$ y $r_{1}, r_{2}$ continuas en $[\alpha, \beta]$ con $0 \le r_{1}(\theta) \le r_{2}(\theta)$. Si $f$ es continua en $D$, entonces:

$$
\iint_{D} f(x,y)\,dA = \int_{\alpha}^{\beta}\int_{r_{1}(\theta)}^{r_{2}(\theta)} f(r\cos\theta, r\sin\theta)\,r\,dr\,d\theta.
$$

**Receta:**

1. Dibuje la región. Identifique qué ángulos la barren: $\alpha \le \theta \le \beta$.

2. Para cada ángulo fijo, recorra el rayo desde el origen: ¿en qué radio entra ($r_{1}(\theta)$) y en cuál sale ($r_{2}(\theta)$)?

3. Reemplace $x = r\cos\theta$, $y = r\sin\theta$ y no olvide el factor $r$.

*(Es un caso particular del teorema general de cambio de variables, que veremos la próxima clase.)*

### Ejemplos de integración en coordenadas polares

#### Ejemplo 1: el área del disco

El disco $D_{R}$ en polares es el rectángulo $0 \le r \le R$, $0 \le \theta \le 2\pi$:

$$
\text{Área}(D_{R}) = \iint_{D_{R}} 1\,dA = \int_{0}^{2\pi}\int_{0}^{R} r\,dr\,d\theta = \int_{0}^{2\pi} \frac{R^{2}}{2}\,d\theta = 2\pi \cdot \frac{R^{2}}{2} = \pi R^{2}.
$$

Compare con la forma cartesiana, $\int_{-R}^{R} 2\sqrt{R^{2}-x^{2}}\,dx$, que requiere la sustitución trigonométrica $x = R\sin t$. En polares la cuenta es inmediata porque la región es un rectángulo en $(r, \theta)$ y el integrando se separa.

**Consecuencia:** la densidad uniforme en $D_{R}$ es $p(x,y) = \dfrac{1}{\pi R^{2}}$ en $D_{R}$.

#### Ejemplo 2: un cuarto de corona

Sea $D = \{(x,y) : 1 \le x^{2} + y^{2} \le 4, \; x \ge 0, \; y \ge 0\}$. Calcule $\iint_{D} x\,dA$.

En polares: $0 \le \theta \le \dfrac{\pi}{2}$; cada rayo entra en $r = 1$ y sale en $r = 2$.

$$
\iint_{D} x\,dA = \int_{0}^{\pi/2}\int_{1}^{2} (r\cos\theta)\,r\,dr\,d\theta = \left(\int_{0}^{\pi/2} \cos\theta\,d\theta\right)\left(\int_{1}^{2} r^{2}\,dr\right) = 1 \cdot \frac{7}{3} = \frac{7}{3}.
$$

#### Ejemplo 3: cuando el radio depende del ángulo

El disco de radio $1$ centrado en $(1,0)$:

$$
(x - 1)^{2} + y^{2} \le 1 \iff x^{2} + y^{2} \le 2x.
$$

En polares: $r^{2} \le 2r\cos\theta$, es decir, $0 \le r \le 2\cos\theta$, $-\dfrac{\pi}{2} \le \theta \le \dfrac{\pi}{2}$.

Verifiquemos su área:

$$
\int_{-\pi/2}^{\pi/2}\int_{0}^{2\cos\theta} r\,dr\,d\theta = \int_{-\pi/2}^{\pi/2} 2\cos^{2}\theta\,d\theta = \int_{-\pi/2}^{\pi/2} (1 + \cos 2\theta)\,d\theta = \pi. \quad \checkmark
$$

Aquí la región no es un rectángulo en $(r, \theta)$: el radio de salida $r_{2}(\theta) = 2\cos\theta$ depende del ángulo.

> **Moraleja:** polares conviene cuando la región y/o el integrando se describen bien con $r$ y $\theta$.

## Integrales impropias en $\mathbb{R}^{2}$ y cálculo de la integral Gaussiana

### Integrales impropias en $\mathbb{R}^{2}$

Para una densidad en todo el plano necesitamos integrar sobre $\mathbb{R}^{2}$, que no es acotado.

**Definición.** Sea $f \ge 0$ continua en $\mathbb{R}^{2}$. Definimos:

$$
\iint_{\mathbb{R}^{2}} f\,dA = \lim_{R \rightarrow \infty} \iint_{D_{R}} f\,dA,
$$

donde $D_{R}$ es el disco de radio $R$. Si el límite es finito, decimos que la integral **converge**.

* Como $f \ge 0$, la función $R \mapsto \iint_{D_{R}} f\,dA$ es creciente: el límite siempre existe (finito o $+\infty$).

* **Hecho:** para $f \ge 0$ continua, el resultado es el mismo si en vez de discos usamos cuadrados $Q_{a} = [-a,a]^{2}$ con $a \rightarrow \infty$. (Lo verificaremos para nuestro caso.)

* Igual que en 1D: $\int_{-\infty}^{\infty} g = \lim_{a \rightarrow \infty} \int_{-a}^{a} g$ para $g \ge 0$.

Ahora $\mathbb{P}((X,Y) \in \mathbb{R}^{2}) = \iint_{\mathbb{R}^{2}} p\,dA = 1$ tiene sentido para densidades positivas en todo el plano.

### El momento clave: pasar a polares

Queremos calcular:

$$
I^{2} = \iint_{\mathbb{R}^{2}} e^{-(x^{2} + y^{2})}\,dA.
$$

* **Paso 1 (polares en un disco).** Sea $f(x,y) = e^{-(x^{2} + y^{2})} = e^{-r^{2}}$.

  $$
  \iint_{D_{R}} e^{-(x^{2} + y^{2})}\,dA = \int_{0}^{2\pi}\int_{0}^{R} e^{-r^{2}}\,r\,dr\,d\theta = 2\pi\left[-\frac{1}{2}e^{-r^{2}}\right]_{0}^{R} = \pi(1 - e^{-R^{2}}).
  $$

  ¡El factor $r$ es justo la derivada que faltaba! $\left(\frac{d}{dr}e^{-r^{2}} = -2r\,e^{-r^{2}}\right)$.

* **Paso 2 (límite).**

  $$
  \iint_{\mathbb{R}^{2}} e^{-(x^{2} + y^{2})}\,dA = \lim_{R \rightarrow \infty} \pi(1 - e^{-R^{2}}) = \pi.
  $$

### ¿Por qué funciona el truco?

*(La diapositiva 17 ilustra el encaje geométrico* $D_{a} \subset Q_{a} \subset D_{a\sqrt{2}}$ *entre discos y cuadrados centrado en el origen).*

* $e^{-x^{2}}$ sola no tiene primitiva elemental.

* En 2D, $e^{-(x^{2} + y^{2})}$ es a la vez:

  * un producto $e^{-x^{2}}e^{-y^{2}}$ (bueno para cuadrados y Fubini);

  * una función radial $e^{-r^{2}}$ (buena para discos y polares).

* El jacobiano $r$ aporta el factor que hace la integral elemental:

  $$
  \int r\,e^{-r^{2}}\,dr = -\frac{1}{2}e^{-r^{2}}.
  $$

**Verificación numérica** (regla del punto medio en $[-6, 6]$ con $1200$ subintervalos): $1.7724539$; y $\sqrt{\pi} = 1.7724538509\dots$

> **Observación:** no existe una fórmula elemental para $\int_{0}^{b} e^{-x^{2}}\,dx$ con $b$ finito; esos valores se calculan numéricamente (tablas o software). Lo que se puede calcular exactamente es la integral sobre toda la recta.

## La densidad normal (Campana de Gauss)

### La densidad normal estándar

Volvamos a $p(z) = C\,e^{-z^{2}/2}$. Con $z = \sqrt{2}x$:

$$
\int_{-\infty}^{\infty} e^{-z^{2}/2}\,dz = \sqrt{2}\int_{-\infty}^{\infty} e^{-x^{2}}\,dx = \sqrt{2}\sqrt{\pi} = \sqrt{2\pi}.
$$

Por lo tanto $C = 1/\sqrt{2\pi} \approx 0.3989$.

**Definición.** La **densidad normal estándar** es:

$$
\varphi(z) = \frac{1}{\sqrt{2\pi}}e^{-z^{2}/2}, \qquad z \in \mathbb{R}.
$$

Si $Z$ tiene densidad $\varphi$ escribimos $Z \sim N(0, 1)$.

* $\varphi > 0$, es par (simétrica respecto de $0$), tiene su máximo $\varphi(0) \approx 0.399$ en $z = 0$.

* Decae muy rápido: $\varphi(3) \approx 0.0044$, $\varphi(4) \approx 0.00013$.

La curva roja del primer gráfico es exactamente $\varphi$.

### Media y varianza de la normal estándar

Sea $X$ una variable aleatoria en $\mathbb{R}$ con densidad de probabilidad $\rho(x)$.

* **Media.** Se define su media o esperanza como:
  $$
  \mu = E[X] = \int_{-\infty}^{\infty} x\rho(x)\,dx.
  $$

* **Varianza.** Definimos su varianza:
  $$
  \operatorname{Var}(X) = E[(X - \mu)^{2}] = \int_{-\infty}^{\infty} (x - \mu)^{2}\rho(x)\,dx.
  $$

Como la normal $Z$ tiene densidad de probabilidad $\varphi(z)$ que es par, vemos que $z\,\varphi(z)$ es impar y así $E[Z] = \int_{-\infty}^{\infty} z\,\varphi(z)\,dz = 0$.

Con respecto a la varianza: $\operatorname{Var}(Z) = E[Z^{2}] = \int_{-\infty}^{\infty} z^{2}\varphi(z)\,dz$. Por partes con $u = z$, $dv = z\,e^{-z^{2}/2}\,dz$:

$$
\int_{-a}^{a} z \cdot z\,e^{-z^{2}/2}\,dz = \left[-z\,e^{-z^{2}/2}\right]_{-a}^{a} + \int_{-a}^{a} e^{-z^{2}/2}\,dz = -2a\,e^{-a^{2}/2} + \int_{-a}^{a} e^{-z^{2}/2}\,dz.
$$

Con $a \rightarrow \infty$: $2a\,e^{-a^{2}/2} \rightarrow 0$, y queda $\sqrt{2\pi}$. Dividiendo por $\sqrt{2\pi}$:

$$
E[Z] = 0, \qquad \operatorname{Var}(Z) = 1.
$$

Es decir, $Z$ ya está estandarizada: es la campana que aparece al estandarizar datos.

### La normal $N(\mu, \sigma^{2})$

Los datos originales no están estandarizados: la altura tiene centro $\mu \approx 170$ y dispersión $\sigma \approx 9$. Si $Z \sim N(0, 1)$, definimos:

$$
X = \mu + \sigma Z \qquad \left(\text{equivalentemente } Z = \frac{X - \mu}{\sigma}\right).
$$

Para $a < b$, con el cambio de variable $z = \dfrac{x - \mu}{\sigma}$, $dz = \dfrac{dx}{\sigma}$:

$$
\mathbb{P}(a \le X \le b) = \mathbb{P}\left(\frac{a - \mu}{\sigma} \le Z \le \frac{b - \mu}{\sigma}\right) = \int_{(a-\mu)/\sigma}^{(b-\mu)/\sigma} \varphi(z)\,dz = \int_{a}^{b} \frac{1}{\sigma}\varphi\left(\frac{x - \mu}{\sigma}\right)dx.
$$

Luego $X$ tiene densidad:

$$
p(x) = \frac{1}{\sigma\sqrt{2\pi}}e^{-\frac{(x - \mu)^{2}}{2\sigma^{2}}}, \qquad X \sim N(\mu, \sigma^{2}),
$$

con $E[X] = \mu + \sigma E[Z] = \mu$ y $\operatorname{Var}(X) = \sigma^{2}\operatorname{Var}(Z) = \sigma^{2}$.

> Observe el factor $\frac{1}{\sigma}$: es el "jacobiano" en 1D. Estirar la variable por $\sigma$ aplana la densidad por $\sigma$ para que el área siga siendo $1$.

## Ejercicios y Resumen

### Ejercicios

1. Calcule $\iint_{D} \sqrt{x^{2} + y^{2}}\,dA$ donde $D$ es el disco de radio $2$. Deduzca la distancia media al centro de un punto uniforme en $D$.

2. Sea $D = \{(x,y) : x^{2} + y^{2} \le 9, \; y \ge 0\}$ (semidisco). Calcule $\iint_{D} y\,dA$.

3. Calcule el área de la región dentro del círculo $r = 2\sin\theta$ (dibújela: ¿qué círculo es?).

4. Use polares para calcular $\iint_{\mathbb{R}^{2}} \frac{1}{(1 + x^{2} + y^{2})^{2}}\,dA$ y encuentre $C$ tal que $\frac{C}{(1 + x^{2} + y^{2})^{2}}$ sea una densidad en $\mathbb{R}^{2}$.

5. Calcule $\int_{0}^{\infty} e^{-3x^{2}}\,dx$ usando $\int_{-\infty}^{\infty} e^{-x^{2}}\,dx = \sqrt{\pi}$.

#### Respuestas

1. $\int_{0}^{2\pi}\int_{0}^{2} r \cdot r\,dr\,d\theta = \frac{16\pi}{3}$; distancia media $= \frac{16\pi/3}{4\pi} = \frac{4}{3}$.

2. $\int_{0}^{\pi}\int_{0}^{3} r\sin\theta \cdot r\,dr\,d\theta = 2 \cdot 9 = 18$.

3. Es el círculo de radio $1$ centrado en $(0, 1)$, con $0 \le \theta \le \pi$: área $\pi$.

4. $\int_{0}^{2\pi}\int_{0}^{\infty} \frac{r}{(1 + r^{2})^{2}}\,dr\,d\theta = 2\pi \cdot \frac{1}{2} = \pi$, luego $C = \frac{1}{\pi}$.

5. Con $u = \sqrt{3}x$: $\frac{1}{\sqrt{3}} \cdot \frac{\sqrt{\pi}}{2} = \frac{1}{2}\sqrt{\frac{\pi}{3}} \approx 0.5117$.

### Resumen

* Al cambiar de variables cambian el integrando, la región y el elemento de área.

* En polares $x = r\cos\theta$, $y = r\sin\theta$, el jacobiano es $\vert \det DT \vert = r$:
  $$
  \iint_{D} f\,dA = \int_{\alpha}^{\beta}\int_{r_{1}(\theta)}^{r_{2}(\theta)} f(r\cos\theta, r\sin\theta)\,r\,dr\,d\theta.
  $$

* Polares conviene para discos, coronas, sectores y funciones de $x^{2} + y^{2}$.

* Integral impropia en $\mathbb{R}^{2}$: límite sobre discos $D_{R}$, $R \rightarrow \infty$.

* Elevando al cuadrado y pasando a polares: $\int_{-\infty}^{\infty} e^{-x^{2}}\,dx = \sqrt{\pi}$.

* Normal estándar $\varphi(z) = \frac{1}{\sqrt{2\pi}}e^{-z^{2}/2}$, $E[Z] = 0$, $\operatorname{Var}(Z) = 1$; vía $z = \frac{x - \mu}{\sigma}$ se obtiene $N(\mu, \sigma^{2})$.

* **Próxima clase:** transformaciones lineales de datos, jacobiano general.