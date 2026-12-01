# Clase 11: Extremos locales y puntos críticos

**Cálculo para Ciencia de Datos**
Capítulo 3. Derivadas y Optimización.
Eduardo Cerpa
Instituto de Ingeniería Matemática y Computacional
Facultad de Matemáticas
Pontificia Universidad Católica de Chile
2do semestre 2026

## Repaso de la clase anterior

En la clase anterior:

* Formulamos un problema de mínimos cuadrados para un sistema lineal perturbado.

* Definimos $E(x) = \Vert Ax - b \Vert_{2}^{2}$ y calculamos:

  $$
  \nabla E(x) = 2A^{T}(Ax - b).
  $$

* Los candidatos a solución satisfacen $\nabla E(x) = 0$, es decir, las ecuaciones normales:

  $$
  (A^{T}A)x = A^{T}b.
  $$

* Vimos la interpretación geométrica de esta solución aproximada.

**Pregunta:** ¿Por qué la condición $\nabla f(x) = 0$ aparece al buscar mínimos y máximos?

## Objetivos de la Clase 11

1. Retomar el ejemplo de la Regresión Lineal.

2. Definir mínimos y máximos locales y globales.

3. Justificar la condición necesaria de primer orden $\nabla E(x) = 0$.

4. Introducir los puntos críticos.

5. Comprender por qué un punto crítico puede ser mínimo, máximo o silla.

## Ejemplo de la clase: Regresión lineal

Consideremos los datos:

$$
(1, 2), \qquad (2, 3), \qquad (3, 5).
$$

Queremos ajustar una recta que nos dé un modelo $y = ax + b$ que mejor prediga la variable $y$ en función de $x$. Definimos una función de pérdida que trataremos de minimizar:

$$
L(a,b) = \sum_{i=1}^{3} (y_{i} - (ax_{i} + b))^{2}.
$$

Podemos escribir:

$$
L(a,b) = (2 - a - b)^{2} + (3 - 2a - b)^{2} + (5 - 3a - b)^{2}.
$$

Al expandir los cuadrados obtenemos:

$$
L(a,b) = 14a^{2} + 12ab + 3b^{2} - 46a - 20b + 38.
$$

Observamos la aparición del término $12ab$. Este término mezcla simultáneamente los parámetros $a$ y $b$.

En la Clase 4 usamos geometría analítica para encontrar los centros de las curvas de nivel (elipses rotadas) y ver que estos son $a = 3/2$ y $b = 1/3$. Ahora queremos resolver este problema usando herramientas de optimización en varias variables.

Dados los tres datos, el mejor modelo lineal que andamos buscando viene dado por:

$$
y = \frac{3}{2}x + \frac{1}{3}.
$$

## Extremos globales y locales

### Definición: Extremos globales

Sea $f: D \subset \mathbb{R}^{n} \rightarrow \mathbb{R}$.

* $x_{*} \in D$ es un **mínimo global** si:

  $$
  f(x_{*}) \le f(x) \quad \text{para todo } x \in D.
  $$

* $x^{*} \in D$ es un **máximo global** si:

  $$
  f(x^{*}) \ge f(x) \quad \text{para todo } x \in D.
  $$

Un extremo global compara el valor de la función con todos los puntos del dominio.

### Definición: Extremos locales

Sea $f: D \subset \mathbb{R}^{n} \rightarrow \mathbb{R}$.

* Un punto $x_{0}$ es un **mínimo local** si existe $r > 0$ tal que:

  $$
  f(x_{0}) \le f(x) \quad \text{para todo } x \in D \cap B(x_{0}, r).
  $$

* Análogamente, un punto $x_{0}$ es un **máximo local** si existe $r > 0$ tal que:

  $$
  f(x_{0}) \ge f(x) \quad \text{para todo } x \in D \cap B(x_{0}, r).
  $$

Un extremo local solo compara puntos cercanos.

## Condición necesaria de primer orden

Notar que dado un conjunto $D \subset \mathbb{R}^{n}$, decimos que $x_{0}$ es un **punto interior** de $D$ si existe $r > 0$ tal que $B(x_{0}, r) \subset D$.

### Teorema de Fermat en varias variables

Sea $f: D \subset \mathbb{R}^{n} \rightarrow \mathbb{R}$ diferenciable en un punto interior $x_{0}$. Si $x_{0}$ es un mínimo o máximo local, entonces:

$$
\nabla f(x_{0}) = 0.
$$

> **Atención:** La condición es necesaria, pero no suficiente. Existen puntos $x_{0}$ tales que se tiene la condición $\nabla f(x_{0}) = 0$ pero no son ni mínimos ni máximos locales.

### Demostración mediante rectas

Sea $u \in \mathbb{R}^{n}$ unitario y definamos la función auxiliar:

$$
g_{u}(t) = f(x_{0} + tu).
$$

Si $x_{0}$ es un extremo local de $f$, entonces $t = 0$ es un extremo local de $g_{u}$. Por el Teorema de Fermat en una variable, podemos estar seguros de que:

$$
g_{u}^{\prime}(0) = 0.
$$

Pero como sabemos que:

$$
g_{u}^{\prime}(0) = D_{u}f(x_{0}) = \nabla f(x_{0}) \cdot u,
$$

entonces tenemos que:

$$
\nabla f(x_{0}) \cdot u = 0.
$$

Como la elección de $u$ es arbitraria, podemos tomar sucesivamente $u = e_{i}$, así $\dfrac{\partial f}{\partial x_{i}}(x_{0}) = 0$ $\forall i = 1, \dots, n$. Luego, todas las componentes del gradiente son cero y:

$$
\nabla f(x_{0}) = 0.
$$

## Puntos críticos

### Definición: Puntos críticos

Un punto $x_{0}$ es un **punto crítico** de $f$ si:

$$
\nabla f(x_{0}) = 0.
$$

* Los extremos locales interiores de una función diferenciable deben pertenecer al conjunto de puntos críticos.

* Resolver $\nabla f = 0$ genera candidatos, no una clasificación.

### Tres ejemplos fundamentales

| Clasificación | Función | Gradiente | Comportamiento en $(0,0)$ |
| :--- | :--- | :--- | :--- |
| **Mínimo** | $f_{1}(x,y) = x^{2} + y^{2}$ | $\nabla f_{1} = (2x, 2y)$ | $(0,0)$ es mínimo global. |
| **Máximo** | $f_{2}(x,y) = -x^{2} - y^{2}$ | $\nabla f_{2} = (-2x, -2y)$ | $(0,0)$ es máximo global. |
| **Silla** | $f_{3}(x,y) = x^{2} - y^{2}$ | $\nabla f_{3} = (2x, -2y)$ | $(0,0)$ no es extremo. |

### ¿Por qué $x^{2} - y^{2}$ tiene un punto silla?

* Sobre el eje $y = 0$, $f(x,0) = x^{2} \ge 0$.

* Sobre el eje $x = 0$, $f(0,y) = -y^{2} \le 0$.

En todo entorno del origen hay puntos donde $f > 0$ y puntos donde $f < 0$. El gradiente es cero, pero no existe máximo ni mínimo local. *(En la figura de la diapositiva 16 se muestran las curvas de nivel hiperbólicas $x^{2} - y^{2} = c$ cruzándose en el origen)*.

En Cálculo de una variable está el caso similar de $g(x) = x^{3}$ y $x_{0} = 0$.

### Ejemplo: encontrar puntos críticos

Sea:

$$
f(x,y) = x^{3} - 3x + y^{2}.
$$

Entonces:

$$
\nabla f(x,y) = (3x^{2} - 3, 2y).
$$

Los puntos críticos satisfacen:

$$
3x^{2} - 3 = 0, \qquad 2y = 0.
$$

Por tanto, $(1,0)$ y $(-1,0)$ son los candidatos. Todavía falta decidir la naturaleza de cada uno.

## Retorno a Regresión lineal y mínimos cuadrados

### Ejemplo de la clase: Regresión lineal

Retomamos el caso con $3$ datos: al expandir los cuadrados obtenemos:

$$
L(a,b) = 14a^{2} + 12ab + 3b^{2} - 46a - 20b + 38.
$$

Buscamos puntos críticos imponiendo $\nabla L(a,b) = 0$ y llegamos a un único candidato:

$$
a_{0} = \frac{3}{2}, \qquad b_{0} = \frac{1}{3}.
$$

#### Caso general

Notar que podemos usar la misma herramienta para encontrar el mejor modelo $y = ax + b$ para predecir a partir de $n$ datos $(x_{i}, y_{i})$. Debemos encontrar $a, b$ que minimicen la función de pérdida:

$$
L(a,b) = \sum_{i=1}^{n} (y_{i} - (ax_{i} + b))^{2}.
$$

Desarrollando llegamos a:

$$
L(a,b) = a^{2}\left(\sum x_{i}^{2}\right) + nb^{2} + 2ab\left(\sum x_{i}\right) - 2a\left(\sum x_{i}y_{i}\right) - 2b\left(\sum y_{i}\right) + \left(\sum y_{i}^{2}\right).
$$

Imponiendo $\nabla L(a,b) = 0$ llegamos a un único candidato:

$$
a_{0} = ? \qquad b_{0} = ? \quad \text{(TAREA)}
$$

### Retorno a mínimos cuadrados

Para:

$$
E(x) = \Vert Ax - b \Vert_{2}^{2},
$$

calculamos:

$$
\nabla E(x) = 2A^{T}(Ax - b).
$$

Los puntos críticos satisfacen:

$$
A^{T}Ax = A^{T}b.
$$

En la Clase 10 demostramos en un ejemplo que el candidato era el mínimo global. Necesitamos una herramienta general para clasificar puntos críticos.

## Puntos de frontera y ejercicio

### Puntos de frontera

El teorema $\nabla f(x_{0}) = 0$ exige que $x_{0}$ sea un punto interior del dominio. Por ejemplo, al minimizar:

$$
f(x) = x \quad \text{en } [0, 1],
$$

el mínimo global es $x = 0$, pero $f^{\prime}(0) = 1 \neq 0$.

En problemas con dominio cerrado debemos estudiar:

* puntos críticos interiores;

* puntos de la frontera;

* valores en vértices o extremos del dominio.

### Ejercicio

Encuentre los puntos críticos de:

$$
f(x,y) = x^{4} + y^{4} - 2x^{2} - 4y^{2}.
$$

**Preguntas:**

1. Calcule $\nabla f$.

2. Resuelva $\nabla f = 0$.

3. ¿Puede decidir todavía cuáles son mínimos o máximos?

## Resumen

* Los extremos globales comparan todo el dominio; los locales, un entorno.

* Un extremo local interior de una función diferenciable satisface $\nabla f(x_{0}) = 0$.

* Los puntos críticos son candidatos a extremos.

* La condición $\nabla f = 0$ no distingue mínimos, máximos y puntos silla.

* Los puntos en la frontera del dominio deben estudiarse por separado.

**Próxima clase:** Taylor de segundo orden y matriz hessiana.