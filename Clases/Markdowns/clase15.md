# Clase 15: Problemas de optimización con restricciones. Multiplicadores de Lagrange.

**Cálculo para Ciencia de Datos**
Capítulo 3. Derivadas y Optimización.
Eduardo Cerpa
Instituto de Ingeniería Matemática y Computacional
Facultad de Matemáticas
Pontificia Universidad Católica de Chile
2do semestre 2026

## Motivación

Hasta ahora hemos optimizado sobre todo $\mathbb{R}^{n}$, es decir, hemos buscado vectores $x$ en todo $\mathbb{R}^{n}$ que optimicen una función $f:\mathbb{R}^{n}\rightarrow\mathbb{R}$. Sin embargo, en muchas aplicaciones las variables deben satisfacer restricciones:

* probabilidades que suman uno;

* presupuestos fijos;

* balances físicos;

* normas o energías prescritas;

* sistemas lineales exactos.

¿Cómo optimizar respetando una restricción?

## Objetivos de la Clase 15

1. Estudiar problemas de optimización en donde las variables deben respetar restricciones.

2. Usar el método de los multiplicadores de Lagrange.

3. Resolver ejemplos con una y varias restricciones.

## Problemas con una restricción

Tenemos una función $f:\mathbb{R}^{n}\rightarrow\mathbb{R}$ a la que le buscamos un mínimo o máximo. La dificultad extra es que las coordenadas del vector $x$ no se mueven libremente, sino que deben satisfacer ciertas restricciones. Esta restricción la denotaremos con una función $g$.

Consideremos así el siguiente problema:

$$
\min_{x \in \mathbb{R}^{n}} f(x) \quad \text{sujeto a } g(x) = 0.
$$

El **conjunto factible** es el conjunto en donde se puede mover la variable $x$ que respete la restricción:

$$
S = \{x \in \mathbb{R}^{n} : g(x) = 0\}.
$$

### Ejemplo

Si queremos calcular la distancia mínima del origen a la recta $x + 2y = 5$, podemos plantear un problema de minimización de:

$$
f(x,y) = x^{2} + y^{2}
$$

sujeto a:

$$
g(x,y) = x + 2y - 5 = 0.
$$

## Geometría de la restricción y del extremo restringido

### Geometría de la restricción

Sea $x_{0}$ un elemento en $S = \{x \in \mathbb{R}^{n} : g(x) = 0\}$. Supongamos que $r:\mathbb{R}\rightarrow\mathbb{R}^{n}$ es una función tal que $r(t)$ es una curva contenida en $S$ tal que $r(0) = x_{0}$. Entonces, tenemos:

$$
g(r(t)) = 0.
$$

Usamos regla de la cadena y derivamos:

$$
\nabla g(r(t)) \cdot r^{\prime}(t) = 0.
$$

Por lo tanto, $\nabla g(r(t))$ es perpendicular a la curva $r(t)$ que vive en $S$, ya que $r^{\prime}(t)$ es siempre un vector tangente a la curva.

Como $r(t)$ representa cualquier curva con $r(0) = x_{0}$, se concluye que $\nabla g(x_{0})$ es perpendicular a la superficie $S$.

### Geometría del extremo restringido y conclusión

Supongamos que hemos encontrado efectivamente un vector $x_{*}$ que es solución del problema de minimizar $f$ dentro del conjunto $S$. Si nos damos nuevamente una curva $r(t)$ que vive en $S$ y tal que en este caso $r(0) = x_{*}$, nos damos cuenta de que la función $t \rightarrow f(r(t))$ debe tener un mínimo en $t = 0$.

Así, derivando llegamos a:

$$
\nabla f(r(t)) \cdot \dot{r}(t) = 0.
$$

Evaluamos en $t = 0$ y vemos que $\nabla f(x_{*})$ también es perpendicular a la curva $r(t)$ y por consecuencia es perpendicular a $S$.

> **CONCLUSIÓN:** Si $x_{*}$ es un mínimo de la función $f$ si nos restringimos a $S$, entonces los vectores $\nabla f(x_{*})$ y $\nabla g(x_{*})$ deben ser paralelos, es decir, existe $\lambda \in \mathbb{R}$ tal que:
>
> $$
> \nabla f(x_{*}) = \lambda \nabla g(x_{*}).
> $$
>
> Al parámetro $\lambda$ le llamamos el **multiplicador de Lagrange**.

*(En la figura esquemática de Lagrange de la diapositiva 8 se muestran las curvas de nivel* $f(x,y) = d_{1}, d_{2}, d_{3}$ *junto con la curva de restricción* $g(x,y) = c$*, destacando que en el extremo restringido —punto de tangencia— el gradiente de* $f$ *es paralelo al gradiente de* $g$*).*

## Método de los multiplicadores de Lagrange y ejemplos

### Método de los multiplicadores de Lagrange

Dadas las funciones $f$ y $g$, debemos buscar un vector $x_{*}$ tal que esté en $S$, es decir, tal que $g(x_{*}) = 0$ y además tal que existe $\lambda \in \mathbb{R}$ que cumple:

$$
\nabla f(x) = \lambda \nabla g(x).
$$

Podemos escribir estas condiciones de forma más compacta al definir la función **Lagrangiana**:

$$
\mathcal{L}(x, \lambda) = f(x) - \lambda g(x)
$$

e imponer las condiciones:

$$
\nabla \mathcal{L}(x, \lambda) = 0.
$$

Equivalentemente:

$$
\nabla f(x) = \lambda \nabla g(x), \qquad g(x) = 0.
$$

### Ejemplo 1: distancia mínima a una recta

Minimicemos:

$$
f(x,y) = x^{2} + y^{2}
$$

sujeto a:

$$
g(x,y) = x + 2y - 5 = 0.
$$

Las ecuaciones son:

$$
(2x, 2y) = \lambda(1, 2), \qquad x + 2y = 5.
$$

De las primeras:

$$
x = \frac{\lambda}{2}, \qquad y = \lambda.
$$

Sustituyendo:

$$
\frac{\lambda}{2} + 2\lambda = 5 \implies \lambda = 2.
$$

Así:

$$
(x_{*}, y_{*}) = (1, 2).
$$

#### Interpretación del ejemplo

El punto $(1, 2)$ es el punto de la recta $x + 2y = 5$ más cercano al origen. El vector posición $(1, 2)$ es paralelo al vector normal de la recta $\nabla g = (1, 2)$.

### Ejemplo 2: máximo y mínimo sobre una circunferencia

Optimicemos:

$$
f(x,y) = 3x + 4y
$$

sujeto a:

$$
x^{2} + y^{2} = 1.
$$

Las ecuaciones de Lagrange son:

$$
(3, 4) = \lambda(2x, 2y), \qquad x^{2} + y^{2} = 1.
$$

Así, $(x, y)$ es paralelo a $(3, 4)$. Los candidatos son $(3/5, 4/5)$ y $(-3/5, -4/5)$.

Los valores son $5$ y $-5$.

## Problema con varias restricciones

Para:

$$
\min_{x \in \mathbb{R}^{n}} f(x) \quad \text{sujeto a } g_{1}(x) = \dots = g_{q}(x) = 0,
$$

la condición necesaria es:

$$
\nabla f(x_{*}) = \sum_{j=1}^{q} \lambda_{j}\nabla g_{j}(x_{*}).
$$

La función de Lagrange es:

$$
\mathcal{L}(x, \lambda) = f(x) - \sum_{j=1}^{q} \lambda_{j}g_{j}(x).
$$

Debemos resolver $n + q$ ecuaciones para $n + q$ incógnitas.

### Ejemplo con dos restricciones

Encuentre el valor máximo de la función:

$$
h(x,y,z) = x + 2y + 3z
$$

en la curva que se forma al intersectar el plano $x - y + z = 1$ y el cilindro $x^{2} + y^{2} = 1$.

#### Solución

Debemos ocupar el método de los multiplicadores de Lagrange. Definimos:

$$
\mathcal{L}(x,y,z,\lambda,\mu) = x + 2y + 3z - \lambda(x - y + z - 1) - \mu(x^{2} + y^{2} - 1)
$$

*(Nota: en la diapositiva 14 aparece escrita* $\mathcal{L}(x,y,z,\lambda)$ *omitiendo* $\mu$ *en el argumento izquierdo).*

e imponemos $\nabla \mathcal{L} = 0$ para obtener:

$$
1 = \lambda + 2x\mu, \qquad 2 = -\lambda + 2y\mu,
$$

$$
3 = \lambda, \qquad x - y + z = 1, \qquad x^{2} + y^{2} = 1.
$$

Luego de algunas manipulaciones se llega a:

$$
\frac{1}{\mu^{2}} + \frac{25}{4\mu^{2}} = 1
$$

con lo que se obtiene $\mu = \pm\sqrt{29}/2$.

Esto nos llevará a dos puntos *(Nota: en la diapositiva 15 aparecen escritas las coordenadas con* $\sqrt{29}$ *multiplicando en lugar de dividiendo; los valores correctos al despejar* $x = -\frac{1}{\mu}$ *e* $y = \frac{5}{2\mu}$ *son* $x_{1} = -\frac{2}{\sqrt{29}}, y_{1} = \frac{5}{\sqrt{29}}, z_{1} = 1 + \frac{7}{\sqrt{29}}$ *y análogamente para el Punto 2, lo que da exactamente los valores finales* $3 \pm \sqrt{29}$ *mostrados en la diapositiva)*:

* **Punto 1.** Con $\lambda = 3$ y $\mu = \sqrt{29}/2$ llegamos a:

  $$
  x_{1} = -\frac{2}{\sqrt{29}}, \qquad y_{1} = \frac{5}{\sqrt{29}}, \qquad z_{1} = 1 + \frac{7}{\sqrt{29}}.
  $$

* **Punto 2.** Con $\lambda = 3$ y $\mu = -\sqrt{29}/2$ llegamos a:

  $$
  x_{2} = \frac{2}{\sqrt{29}}, \qquad y_{2} = -\frac{5}{\sqrt{29}}, \qquad z_{2} = 1 - \frac{7}{\sqrt{29}}.
  $$

Estos dos son los extremos de la función $h$ en la región dada. Como es una región cerrada y acotada y la función $h$ es continua, entonces debe haber un mínimo y un máximo. Por esto, nos basta con evaluar para poder discriminar.

Calculemos el valor de la función en esos puntos para saber cuál es el mínimo y cuál es el máximo:

* **Punto 1.** $h\left(-\dfrac{2}{\sqrt{29}}, \dfrac{5}{\sqrt{29}}, 1 + \dfrac{7}{\sqrt{29}}\right) = 3 + \sqrt{29}$.

* **Punto 2.** $h\left(\dfrac{2}{\sqrt{29}}, -\dfrac{5}{\sqrt{29}}, 1 - \dfrac{7}{\sqrt{29}}\right) = 3 - \sqrt{29}$.

**Conclusión:** El Punto 1 es donde se alcanza el máximo de $h$.