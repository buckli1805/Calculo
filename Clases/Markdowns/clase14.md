# Clase 14: Entrenamiento de una red neuronal como ejemplo integrador

**Cálculo para Ciencia de Datos**
Capítulo 3. Derivadas y Optimización.
Eduardo Cerpa
Instituto de Ingeniería Matemática y Computacional
Facultad de Matemáticas
Pontificia Universidad Católica de Chile
2do semestre 2026

## En la clase anterior

* Terminamos de ver el criterio de segundo orden para clasificar extremos locales.

* El criterio trata de formas cuadráticas asociadas a la matriz Hessiana. Se puede analizar a través de los valores propios de la matriz Hessiana.

* Introdujimos el método de descenso de gradiente:

  $$
  x_{k+1} = x_{k} - \alpha \nabla f(x_{k}).
  $$

* Estudiamos el efecto del tamaño del paso.

* Aplicamos el método a funciones cuadráticas y mínimos cuadrados.

* Observamos que una función de pérdida puede disminuir iterativamente.

Hoy entrenaremos una red neuronal.

## Objetivos de la Clase 14

1. Calcular los gradientes mediante la regla de la cadena.

2. Formular un problema de aproximación de una función $f:\mathbb{R}\rightarrow\mathbb{R}$.

3. Definir la pérdida sobre un lote completo de datos.

4. Interpretar una red neuronal como una suma de funciones no lineales.

5. Entrenar los parámetros mediante descenso de gradiente.

6. Distinguir interpolación, aproximación y generalización.

## Aproximar una función a partir de datos

Supongamos que existe una función $f:[-1,1] \subset \mathbb{R} \rightarrow \mathbb{R}$, pero solo conocemos $N$ observaciones $(x_{1}, y_{1}), \dots, (x_{N}, y_{N})$, en donde $y_{i} = f(x_{i})$.

Buscamos una función parametrizada con $\theta = (\theta_{1}, \theta_{2}, \dots, \theta_{P})$ dada por $x \mapsto \hat{y}(x;\theta)$ que reproduzca razonablemente la relación entre $x$ e $y$. Idealmente nos gustaría encontrar valores para los parámetros $\theta$ tales que:

$$
f(x) \approx \hat{y}(x;\theta)
$$

no solo en los datos conocidos sino en todo el dominio de la función.

Aprender una función significa ajustar sus parámetros utilizando datos.

### El ejemplo de la clase

Aproximaremos:

$$
f(x) = x^{2}
$$

en el intervalo $[-1, 1]$ usando cinco observaciones $(x_{i}, y_{i})$:

$$
(-1, 1), \qquad \left(-\frac{1}{2}, \frac{1}{4}\right), \qquad (0, 0), \qquad \left(\frac{1}{2}, \frac{1}{4}\right), \qquad (1, 1).
$$

La relación es no lineal, por lo que una recta no puede representar adecuadamente los cinco datos.

Existe toda un área de la Matemática que busca resolver este problema mediante métodos de aproximación. Se sabe que si andamos buscando un polinomio de grado $2$, entonces conocer $3$ datos son suficientes. Acá nos damos una función cuadrática *(Nota: "cuadrático" en el original)* pero solo como ejemplo.

## Usamos una red neuronal con una capa oculta

Buscaremos una función parametrizada de una forma particular:

$$
\hat{y}(x;\theta) = c + \sum_{k=1}^{K} v_{k}\sigma(a_{k}x + b_{k})
$$

en donde usamos $P = (3K + 1)$ parámetros (números reales) agrupados en:

$$
\theta = (c, v_{1}, \dots, v_{K}, a_{1}, \dots, a_{K}, b_{1}, \dots, b_{K})
$$

y elegimos la función $\sigma(s) = \dfrac{1}{1 + e^{-s}}$. Notar que $\sigma(s)$ es diferenciable y que satisface la fórmula $\sigma^{\prime}(s) = \sigma(s)(1 - \sigma(s))$ que vuelve fácil sus evaluaciones. Esta función es estrictamente creciente y toma valores entre $0$ y $1$.

**Interpretación de parámetros:**

* $a_{k}, b_{k}$ determinan la forma y posición del nodo oculto $k$-ésimo;

* $v_{k}$ determina cuánto aporta ese nodo a la salida;

* $c$ fija un nivel base.

### ¿Por qué incluimos los pesos $v_{k}$?

La estructura:

$$
c + \sum_{k=1}^{K} \sigma(a_{k}x + b_{k})
$$

es una red válida, pero obliga a que todos los $K$ nodos contribuyan con peso $1$.

Una forma más flexible es la que usamos en esta clase:

$$
c + \sum_{k=1}^{K} v_{k}\sigma(a_{k}x + b_{k}).
$$

Así, cada nodo puede:

* contribuir positiva o negativamente;

* aportar con distinta amplitud;

* especializarse en una región del dominio.

### Arquitectura para $K=3$ y funciones base

*(En el esquema de la diapositiva 9 para $K=3$, la entrada $x$ se conecta a los tres nodos ocultos $h_{1}, h_{2}, h_{3}$ mediante los parámetros $(a_{1}, b_{1})$, $(a_{2}, b_{2})$ y $(a_{3}, b_{3})$ respectivamente; luego cada nodo $h_{k}$ se conecta a la salida $\hat{y}$ mediante los pesos $v_{1}, v_{2}, v_{3}$, sumándose finalmente el término $+c$):*

$$
h_{k}(x) = \sigma(a_{k}x + b_{k}), \qquad \hat{y}(x) = c + \sum_{k=1}^{3} v_{k}h_{k}(x).
$$

#### La red como aproximación mediante funciones base

Cada nodo genera una función:

$$
h_{k}(x) = \sigma(a_{k}x + b_{k}).
$$

La salida es una combinación aprendida (al elegir los parámetros):

$$
\hat{y}(x) = c + v_{1}h_{1}(x) + \dots + v_{K}h_{K}(x).
$$

A diferencia de una aproximación con funciones base fijas, aquí aprendemos:

* el nivel basal $c$;

* los coeficientes externos $v_{k}$;

* la ubicación y escala internas $a_{k}, b_{k}$.

## Pérdida individual y pérdida del lote

Para un dato $(x_{i}, y_{i})$ definimos:

$$
\mathcal{L}_{i}(\theta) = \frac{1}{2}(\hat{y}(x_{i};\theta) - y_{i})^{2}.
$$

La pérdida promedio del lote completo es:

$$
\mathcal{J}(\theta) = \frac{1}{N}\sum_{i=1}^{N} \mathcal{L}_{i}(\theta) = \frac{1}{2N}\sum_{i=1}^{N} (\hat{y}_{i} - y_{i})^{2}.
$$

Como queremos elegir los parámetros que minimizan el error o pérdida, queremos resolver el problema:

$$
\min_{\theta \in \mathbb{R}^{P}} \mathcal{J}(\theta).
$$

En general es imposible encontrar los puntos críticos y clasificarlos, por lo que debemos hacer es aplicar el algoritmo *(Nota: "algortimo" en el original)* del descenso del gradiente para aproximarnos a los valores óptimos de los parámetros. A este proceso iterativo de ir buscando valores para los parámetros le llamamos **entrenamiento**.

## Grafo computacional y cálculo de gradientes

### Grafo computacional para un dato

Recordemos que tenemos $N$ datos $(x_{i}, y_{i})$, $K$ nodos y $P = (3K + 1)$ parámetros. Para cada observación $i$ y nodo $k$ tenemos la siguiente cadena que afecta a la parte $\mathcal{L}_{i}$ de la función que queremos minimizar:

$$
z_{ki} = a_{k}x_{i} + b_{k}, \qquad h_{ki} = \sigma(z_{ki}),
$$

$$
\hat{y}_{i} = c + \sum_{k=1}^{K} v_{k}h_{ki}, \qquad \mathcal{L}_{i} = \frac{1}{2}(\hat{y}_{i} - y_{i})^{2}.
$$

Flujo de dependencias:

$$
x_{i} \longrightarrow z_{ki} \longrightarrow h_{ki} \longrightarrow \hat{y}_{i} \longrightarrow \mathcal{L}_{i}.
$$

### Cálculo de gradientes: derivada respecto de la predicción

Definamos el error:

$$
e_{i} = \hat{y}_{i} - y_{i}.
$$

Como $\mathcal{L}_{i} = \dfrac{1}{2}e_{i}^{2}$, tenemos:

$$
\frac{\partial \mathcal{L}_{i}}{\partial \hat{y}_{i}} = e_{i}.
$$

Este término inicia la propagación de derivadas hacia los parámetros.

### Gradientes respecto de $c$ y $v_{k}$

Como $\dfrac{\partial \hat{y}_{i}}{\partial c} = 1$, se obtiene:

$$
\frac{\partial \mathcal{L}_{i}}{\partial c} = \frac{\partial \mathcal{L}_{i}}{\partial \hat{y}_{i}}\frac{\partial \hat{y}_{i}}{\partial c} = e_{i}.
$$

Además, $\dfrac{\partial \hat{y}_{i}}{\partial v_{k}} = h_{ki}$, por lo que:

$$
\frac{\partial \mathcal{L}_{i}}{\partial v_{k}} = \frac{\partial \mathcal{L}_{i}}{\partial \hat{y}_{i}}\frac{\partial \hat{y}_{i}}{\partial v_{k}} = e_{i}h_{ki}.
$$

### Gradiente respecto de $a_{k}$

El parámetro $a_{k}$ afecta la pérdida mediante el camino:

$$
a_{k} \longrightarrow z_{ki} \longrightarrow h_{ki} \longrightarrow \hat{y}_{i} \longrightarrow \mathcal{L}_{i}.
$$

Por la regla de la cadena:

$$
\begin{aligned} \frac{\partial \mathcal{L}_{i}}{\partial a_{k}} &= \frac{\partial \mathcal{L}_{i}}{\partial \hat{y}_{i}}\frac{\partial \hat{y}_{i}}{\partial h_{ki}}\frac{\partial h_{ki}}{\partial z_{ki}}\frac{\partial z_{ki}}{\partial a_{k}} \\ &= e_{i}v_{k}\sigma^{\prime}(z_{ki})x_{i}. \end{aligned}
$$

Así:

$$
\frac{\partial \mathcal{L}_{i}}{\partial a_{k}} = e_{i}v_{k}\sigma^{\prime}(z_{ki})x_{i}.
$$

### Gradiente respecto de $b_{k}$

Como $\dfrac{\partial z_{ki}}{\partial b_{k}} = 1$, tenemos:

$$
\frac{\partial \mathcal{L}_{i}}{\partial b_{k}} = \frac{\partial \mathcal{L}_{i}}{\partial \hat{y}_{i}}\frac{\partial \hat{y}_{i}}{\partial h_{ki}}\frac{\partial h_{ki}}{\partial z_{ki}}\frac{\partial z_{ki}}{\partial b_{k}} = e_{i}v_{k}\sigma^{\prime}(z_{ki}).
$$

Comparando nos damos cuenta de que:

$$
\frac{\partial \mathcal{L}_{i}}{\partial a_{k}} = x_{i}\frac{\partial \mathcal{L}_{i}}{\partial b_{k}}.
$$

### Gradientes del lote completo

Por linealidad de la derivada:

$$
\nabla \mathcal{J} = \frac{1}{N}\sum_{i=1}^{N} \nabla \mathcal{L}_{i}.
$$

En particular, usando los cálculos anteriores llegamos a:

$$
\frac{\partial \mathcal{J}}{\partial c} = \frac{1}{N}\sum_{i=1}^{N} e_{i}, \qquad \frac{\partial \mathcal{J}}{\partial v_{k}} = \frac{1}{N}\sum_{i=1}^{N} e_{i}h_{ki},
$$

$$
\frac{\partial \mathcal{J}}{\partial a_{k}} = \frac{1}{N}\sum_{i=1}^{N} e_{i}v_{k}\sigma^{\prime}(z_{ki})x_{i}, \qquad \frac{\partial \mathcal{J}}{\partial b_{k}} = \frac{1}{N}\sum_{i=1}^{N} e_{i}v_{k}\sigma^{\prime}(z_{ki}).
$$

## Actualización mediante descenso de gradiente

Como ya calculamos los gradientes, podemos proceder con el método del descenso del gradiente. Debemos partir de valores iniciales para los $P = (3K + 1)$ parámetros que llamamos:

$$
c = c^{0}, \qquad v_{k} = v_{k}^{0}, \qquad a_{k} = a_{k}^{0}, \qquad b_{k} = b_{k}^{0}, \quad \text{con } k = 1, 2, \dots, K.
$$

Todos los gradientes se calculan con los parámetros iniciales. Luego actualizamos con paso constante $\alpha = 1$ para hacer la primera iteración:

$$
c^{1} = c^{0} - \alpha\frac{\partial \mathcal{J}}{\partial c}, \qquad v_{k}^{1} = v_{k}^{0} - \alpha\frac{\partial \mathcal{J}}{\partial v_{k}},
$$

$$
a_{k}^{1} = a_{k}^{0} - \alpha\frac{\partial \mathcal{J}}{\partial a_{k}}, \qquad b_{k}^{1} = b_{k}^{0} - \alpha\frac{\partial \mathcal{J}}{\partial b_{k}}.
$$

Luego actualizamos sucesivamente para generar la secuencia $c^{m}, v_{k}^{m}, a_{k}^{m}, b_{k}^{m}$:

$$
c^{m+1} = c^{m} - \alpha\frac{\partial \mathcal{J}}{\partial c}, \qquad v_{k}^{m+1} = v_{k}^{m} - \alpha\frac{\partial \mathcal{J}}{\partial v_{k}},
$$

$$
a_{k}^{m+1} = a_{k}^{m} - \alpha\frac{\partial \mathcal{J}}{\partial a_{k}}, \qquad b_{k}^{m+1} = b_{k}^{m} - \alpha\frac{\partial \mathcal{J}}{\partial b_{k}}.
$$

Propagación hacia adelante, retropropagación y actualización forman una iteración de entrenamiento.

## Resultados numéricos e interpretación del entrenamiento

*(Las diapositivas 19, 22 y 23 muestran respectivamente: (1) la evolución de la aproximación con $K=3$ y $N=5$ en las iteraciones $0, 100, 3000$ y $30000$ convergiendo a $f(x)=x^2$; (2) las funciones ocultas finales $h_1(x), h_2(x), h_3(x)$ y sus contribuciones ponderadas $v_1h_1(x), v_2h_2(x), v_3h_3(x), c$; y (3) la curva de evolución de la pérdida promedio $\mathcal{J}$ en escala logarítmica disminuyendo desde $\approx 10^{-1}$ hasta por debajo de $10^{-11}$ en $30000$ iteraciones).*

### Interpolación de los datos de entrenamiento

Sea un conjunto de datos $(x_{1}, y_{1}), \dots, (x_{N}, y_{N})$. Decimos que una función $g:\mathbb{R}\rightarrow\mathbb{R}$ **interpola** los datos si:

$$
g(x_{i}) = y_{i} \quad \text{para todo } i = 1, \dots, N.
$$

En nuestro ejemplo, después del entrenamiento:

$$
\hat{y}(-1) = 0.99999, \qquad \hat{y}\left(-\frac{1}{2}\right) = 0.250003, \qquad \hat{y}(0) = -0.000004, \qquad \hat{y}\left(\frac{1}{2}\right) = 0.250003, \qquad \hat{y}(1) = 0.99999.
$$

Por tanto, la red interpola los cinco datos.

### Interpolación, aproximación y generalización

* **Interpolación:** coincidencia exacta en los puntos observados.

* **Aproximación:** reproducción razonable de la función también entre los datos.

* **Generalización:** buenas predicciones en puntos no usados durante el entrenamiento.

Distintas funciones pueden interpolar los mismos datos y comportarse de manera diferente entre ellos o fuera del intervalo observado.

> Pérdida de entrenamiento nula implica interpolación, pero no garantiza generalización.

### ¿Cómo construye la red la aproximación?

La aproximación por nuestra red neuronal se descompone como:

$$
\hat{y}(x) = c + v_{1}h_{1}(x) + v_{2}h_{2}(x) + v_{3}h_{3}(x).
$$

En el entrenamiento mostrado:

* el nodo $1$ construye principalmente la rama izquierda;

* el nodo $3$ construye principalmente la rama derecha;

* el nodo $2$ y el sesgo ajustan el nivel central;

* la suma de contribuciones produce la curva final.

### Resultado numérico del entrenamiento

Inicialmente para los parámetros se tomaron los valores:

$$
(a_{1}^{0}, a_{2}^{0}, a_{3}^{0}) = (-2, 0.5, 2), \qquad (b_{1}^{0}, b_{2}^{0}, b_{3}^{0}) = (-0.5, 0, -0.5),
$$

$$
(v_{1}^{0}, v_{2}^{0}, v_{3}^{0}) = (0.4, -0.5, 0.4), \qquad c^{0} = 0.25.
$$

Después del entrenamiento ($30.000$ iteraciones), los parámetros son aproximadamente:

$$
(a_{1}^{30.000}, a_{2}^{30.000}, a_{3}^{30.000}) = (-2.786, 0.512, 2.750), \qquad (b_{1}^{30.000}, b_{2}^{30.000}, b_{3}^{30.000}) = (-2.893, 0.177, -2.742),
$$

$$
(v_{1}^{30.000}, v_{2}^{30.000}, v_{3}^{30.000}) = (2.560, -0.598, 2.714), \qquad c^{30.000} = 0.027.
$$

La red reproduce los cinco datos con error numérico muy pequeño. Los parámetros individuales son menos importantes que la función producida por su combinación.

### Interpolar no significa aprender globalmente $x^{2}$

Los datos solo imponen condiciones en cinco puntos:

* Entre los datos, la forma depende de la arquitectura y del entrenamiento.

* Fuera de $[-1, 1]$, la red no tiene por qué comportarse como $x^{2}$.

* Con pocos datos, muchas funciones distintas pueden tener pérdida nula.

* Datos adicionales permiten evaluar mejor la aproximación.

### ¿Qué ocurre al cambiar $K$?

* $K$ pequeño: modelo simple, menor flexibilidad.

* $K$ mayor: más funciones base y mayor capacidad de ajuste.

* Demasiada capacidad con pocos datos: riesgo de memorizar el conjunto de entrenamiento.

El número de nodos controla parte de la complejidad del modelo.

## Ejercicio y Resumen

### Ejercicio

Considere una red con un solo nodo:

$$
\hat{y}(x) = c + v\sigma(ax + b).
$$

Para un dato $(x_{i}, y_{i})$:

1. escriba $z_{i}$, $h_{i}$, $\hat{y}_{i}$ y $e_{i}$;

2. calcule las derivadas respecto de $c, v, a, b$;

3. explique qué términos deben promediarse cuando hay $N$ datos;

4. escriba una actualización de descenso de gradiente.

### Resumen

* Una red aproxima funciones mediante una suma de funciones no lineales.

* Los parámetros internos determinan la forma de las funciones ocultas.

* Los pesos de salida combinan las funciones ocultas.

* La pérdida promedio mide el ajuste al lote completo.

* La regla de la cadena produce los gradientes de todos los parámetros.

* El descenso de gradiente mejora iterativamente la aproximación.

* Interpolación, aproximación y generalización son conceptos distintos.