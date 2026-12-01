# Clase 3: Proyecciones en Ciencia de Datos

Cálculo para Ciencia de Datos
Capítulo 1. Geometría y Distancias en $\mathbb{R}^{n}$.

## ¿Qué hemos aprendido hasta ahora?

En la clase anterior:
• Las normas miden tamaño.
• Convergencia y nociones topológicas.
• El producto interno mide alineamiento.
• Los ángulos describen similitud.
• La similitud coseno ignora escalas.
Recomendadores utilizan estas propiedades.
Pregunta nueva:
¿Cómo descubrir estructuras en los datos?

## Una pregunta importante

Supongamos que disponemos de la siguiente base de datos de estudiantes:
Altura
| Edad
Peso
| Horas estudio
| Promedio
| Asistencia
(cm)
| (años)
(kg)
| (sem.)
|  | (%)
160
| 19
55
| 8
| 5.1
| 82
165
| 60
20
| 10
| 5.4
| 85
170
| 19
65
| 11
| 5.5
| 87
175
| 70
20
| 13
| 5.8
| 89
180
| 76
21
| 15
| 6.0
| 92
185
| 82
21
| 16
| 6.1
| 94
190
| 87
22
| 18
| 6.3
| 96
Cada fila muestra los atributos de un estudiante, lo que se representa como
un punto de $\mathbb{R}^{6}$.
Pregunta:
¿Contienen las seis variables información realmente distinta?

## Variables redundantes

Ejemplo:
Altura
| Peso
160
| 55
170
| 64
180
| 74
190
| 85
Observación:
Las variables Peso y Altura no parecen ser independientes
Las dos variables contienen información muy similar. Es razonable pensar
que podríamos guardar una sola coordenada para representar su efecto.
Estaríamos de esta forma comprimiendo información sin perder su calidad.

## ¿Observan otros patrones?

Al mirar la tabla aparecen algunas relaciones evidentes.
Altura Peso
Horas de estudio  Promedio
Promedio  Asistencia
Muchas variables parecen moverse juntas.
¿Cómo podemos saber a ciencia cierta cuáles variables tienen un
comportamiento parecido?
La dimensión efectiva podría ser mucho menor que 6.
Este tipo de descubrimiento es fundamental para poder tratar datos de forma
eficiente y poder sacar información de ellos.

## Una nube de datos con estructura

Cada punto representa un estudiante. Observamos que los datos no ocupan
todo el plano, sino que se concentran alrededor de una dirección principal
dominante. La nube parece estar cerca de una recta.
La mayor parte de la información parece vivir en una dimensión
Eduardo Cerpa (UC)
Cálculo para Ciencia de Datos
2do semestre 2026
$7/44$
¿Podemos describir estos dos atributos de un
estudiante con un solo número?
Las características originales del estudiante son dos números:
(altura, peso)
Pero la nube parece estar organizada alrededor de una única dirección.
¿Podemos reemplazar dos coordenadas por una sola?

## Buscando una descripción más simple

Si conocemos la dirección principal, denotada u, podríamos querer mover al
estudiante hasta esa dirección dominante. El punto p representa una versión
simplificada de x que representa estos dos atributos del estudiante.
Queremos que el movimiento sea lo más pequeño posible
La aproximación que minimiza ese movimiento: la
proyección
La proyección es el punto de la dirección principal u más cercano a x. La
proyección de x sobre la dirección principal u es
$Proj_{u}(x)=rac{\langle x,uangle}{||u||^{2}}u|$
Ahora podemos describir al estudiante mediante una sola coordenada (que
representa la distancia de esta proyección al origen). Hemos comprimido la
información de dos números a uno.
Eduardo Cerpa (UC)
Cálculo para Ciencia de Datos
2do semestre 2026
10/44

## Proyectando toda la nube de datos

Azul: datos originales. Verde: proyecciones sobre la dirección principal.
Las líneas punteadas representan la información que se pierde al reemplazar
cada estudiante por su proyección.
La proyección es el punto de la recta más cercano al dato original.

## Compresión de información y reducción de dimensión

Antes teníamos dos variables:
(altura, peso)
Después de proyectar sobre la dirección principal, tenemos solo una
coordenada:
$z=\langle x,uangle$.
Cada estudiante queda representado por un único número.
Hemos reducido la dimensión de los datos sin perder la estructura principal.
¿Cómo elegir la dirección principal?.
Eduardo Cerpa (UC)
Cálculo para Ciencia de Datos
2do semestre 2026
12/44
¿Cómo elegir la dirección principal? Análisis de
Componente Principal
El método PCA busca una dirección
U
que permita explicar mejor la mayor cantidad de variabilidad posible de los
datos.
Luego proyecta todos los datos sobre dicha dirección.
Eduardo Cerpa (UC)
Cálculo para Ciencia de Datos
2do semestre 2026
13/44

## ¿Todas las direcciones comprimen igual?

Podemos proyectar sobre muchas rectas distintas. Pregunta:
¿Cuál de ellas conserva mejor la información?
Eduardo Cerpa (UC)
Cálculo para Ciencia de Datos
2do semestre 2026
14/44

## Midiendo la pérdida de información

Si proyectamos un dato
$x_{i}$
sobre una dirección u, obtenemos
$p_{i}=Proj_{u}(x_{i})$.
La información perdida es
$e_{i}=x_{i}-p_{i}$
Su tamaño se mide mediante
$||e_{i}||=||x_{i}-p_{i}||$.
Queremos que la suma de estos errores sea la más pequeña posible.

## Una interpretación equivalente

La mejor recta es aquella sobre la cual los datos aparecen más dispersos.
PCA busca la dirección de máxima variabilidad.
Máxima variabilidad
Mínimo error de proyección
Eduardo Cerpa (UC)
Cálculo para Ciencia de Datos
2do semestre 2026
16/44

## El problema que resuelve PCA

Buscamos una dirección u que minimice
$E(u)=\sum_{i=1}^{n}||x_{i}-proj_{u}(x_{i})||^{2}.$
Interpretación:
• Proyectamos toda la nube.
• Medimos la información perdida.
• Elegimos la recta con menor pérdida total.
El primer componente principal = la mejor recta para comprimir los datos.

## ¿Qué información se perdió?

Después de proyectar sobre la dirección principal, hemos comprimido los
datos:
$\mathbb{R}^{2}\longrightarrow\mathbb{R}$
Pero las proyecciones no coinciden exactamente con los datos originales. La
información perdida está contenida en los errores
$e_{i}=x_{i}-proj_{u_{1}}(x_{i})$ .
Pregunta:
¿Existe una segunda dirección que explique esos errores?
Eduardo Cerpa (UC)
Cálculo para Ciencia de Datos
2do semestre 2026
18/44

## La información restante

La dirección $u_{1}$ captura la mayor parte de la estructura. La dirección $u_{2}$
explica la variabilidad que quedó sin describir.
Eduardo Cerpa (UC)
Cálculo para Ciencia de Datos
2do semestre 2026
19/44

## Segundo componente principal

Una vez encontrada la mejor recta $u_{1}$, buscamos una segunda dirección:
$u_{2}$.
Condiciones:
Debe ser ortogonal a $u_{1}$.
2
Debe explicar la mayor variabilidad restante.
$u_{2}=$ segunda mejor dirección para describir los datos
Eduardo Cerpa (UC)
Cálculo para Ciencia de Datos
2do semestre 2026
20/44

## Una nueva base adaptada a los datos

Antes utilizábamos:
altura
peso
como coordenadas. PCA construye nuevas coordenadas:
$u_{1}$
$u_{2}$
adaptadas a la nube de datos.
PCA cambia el sistema de coordenadas
Eduardo Cerpa (UC)
Cálculo para Ciencia de Datos
2do semestre 2026
21/44

## ¿Qué hace realmente PCA?

PCA no elimina información. Primero reorganiza la información:
$(altura,peso)\Rightarrow(u_{1},u_{2})$
Después decide cuánta información conservar.
Conservar sólo $u_{1}$
produce compresión.

## Más de dos variables

Si los datos viven en
$\mathbb{R}^{p}$,
PCA construye direcciones
$u_{1},u_{2},...,u_{p}$.
Cada nueva dirección:
es ortogonal a las anteriores;
explica la máxima variabilidad restante.
$u_{1}$, $u_{2}$,..., $u_{p}=$ componentes principales
Eduardo Cerpa (UC)
Cálculo para Ciencia de Datos
2do semestre 2026
23/44

## PCA en tres dimensiones

Objetivo:
Comprender geométricamente cómo PCA encuentra
$u_{1}$,
$u_{2}$,
$u_{3}$
a partir de una nube de datos en
$\mathbb{R}^{3}$.
PCA busca nuevas coordenadas adaptadas a los datos.

## Datos simulados

Supongamos que los datos se generan mediante
donde
$x_{1}=t$
$x_{2}=0.8t+0.3s$
$x_{3}=0.2t+0.7s$
$t\sim N(0,10^{2})$, $s\sim N(0,3^{2})$
Interpretación:
t genera mucha variabilidad.
s genera menos variabilidad.

## Una muestra de los datos

Obs
| $x_{1}$
| $x_{2}$
| $x_{3}$
1
| -12
| -9.4
| -3.5
2
| -8
| -6.7
| -2.3
3
| -5
| -4.1
| -1.5
| -1
| -0.6
| 0.4
5
| 2
| 1.7
| 1.2
6
| 6
| 5.2
| 2.5
7
| 10
| 8.4
| 4.1
8
| 14
| 11.7
| 5.1
Cada fila representa un punto de
$\mathbb{R}^{3}$.

## La nube de datos

La nube presenta una dirección claramente dominante.

## Primer componente principal

PCA busca primero la dirección de máxima variabilidad.
$u_{1}pprox(egin{matrix}0.77\ 0.60\ 0.22\end{matrix})$
Esta dirección explica la mayor parte de la estructura de la nube.
Supongamos que explica
92%
de la variabilidad total.

## La dirección principal


## Compresión en una dimensión

Proyectamos todos los datos sobre
$u_{1}$.
Cada observación queda representada por
$z_{1}=\langle x,u_{1}angle$.
$\mathbb{R}^{3}\longrightarrow\mathbb{R}$
La información principal se conserva.

## ¿Qué información quedó sin explicar?

Después de proyectar sobre $u_{1}$,
todavía observamos cierta dispersión transversal.
La pregunta es:
¿Cuál es la mejor dirección para describir esa variabilidad restante?
Eduardo Cerpa (UC)
Cálculo para Ciencia de Datos
2do semestre 2026
31/44

## Segundo componente principal

Ahora buscamos una dirección
que satisfaga:
$u_{2}$
$u_{2}\perp u_{1}$,
y que explique la máxima variabilidad restante.
En este ejemplo
$u_{2}pprox(egin{matrix}-0.25\ 0.55\ 0.79\end{matrix})$
Supongamos que explica
7%
de la variabilidad.
Las dos primeras componentes
Eduardo Cerpa (UC)
Cálculo para Ciencia de Datos
2do semestre 2026
33/44

## El plano principal

Las dos primeras componentes principales generan un plano.
$P=span\{u_{1},u_{2}\}$.
Al proyectar la nube sobre P, cada observación queda representada por dos
coordenadas:
$(z_{1},z_{2})$.
Eduardo Cerpa (UC)
Cálculo para Ciencia de Datos
2do semestre 2026
34/44

## Tercera componente principal

Finalmente aparece
$u_{3}$,
ortogonal a
$u_{1}$  $u_{2}$.
Contiene la variabilidad restante.
Supongamos que explica
1%.

## Varianza explicada

Componente
| Varianza explicada
PC1
| 92%
PC2
| 7%
PC3
| 1%
$92\%+7\%=99\%$
Conservar únicamente PC1 y PC2 permite describir casi toda la nube.
Eduardo Cerpa (UC)
Cálculo para Ciencia de Datos
2do semestre 2026
36/44

## La idea fundamental

PCA construye una nueva base
$u_{1}$, $u_{2}$, $u_{3}$.
adaptada a la geometría de los datos.
$u_{1}=$ máxima variabilidad
$u_{2}=$
máxima variabilidad restante
$u_{3}=$ variabilidad restante

## ¿Por qué PCA funciona?

Muchos conjuntos de datos reales:
presentan correlaciones;
• contienen redundancia;
viven cerca de un espacio de menor dimensión.
PCA intenta descubrir esa estructura escondida.
Dada una nube de puntos, usamos Regresión Lineal o
Análisis de Componente Principal?
Ambos métodos buscan cosas distintas y entregan direcciones distintas.
Supongamos una nube de datos formada por:
(altura, peso).
La regresión lineal se interesa en la pregunta:
¿Cómo predecir el peso a partir de la altura?
Mientras que PCA se interesa en la pregunta:
¿Cuál es la dirección principal de la nube de datos?

## Regresión lineal: una variable es especial

Buscamos una recta
$y=a+bx$ .
Interpretación:
$x=$ variable explicativa
$y=$ variable respuesta
La regresión minimiza los errores verticales:
$\sum_{i}(y_{i}-\hat{y}_{i})^{2}.$
La regresión no trata a las dos variables de forma simétrica.

## Comparación geométrica

PCA busca la mejor aproximación geométrica de la nube completa.

## ¿Qué minimiza cada método?

Regresión lineal
$\sum_{i}(y_{i}-\hat{y}_{i})^{2}$
Minimiza errores de predicción. Intenta responder:
PCA
¿Qué valor tendrá y si conozco x?
$\sum_{i}||x_{i}-proj_{u}(x_{i})||^{2}$
Minimiza errores de proyección. Intenta responder:
¿Cómo describir los datos usando menos variables?

## Aplicaciones en Ciencia de Datos

Regresión lineal
• Predicción de ventas.
• Predicción de precios.
• Forecasting.
• Modelos explicativos.
PCA
• Reducción de dimensión.
• Visualización.
• Preprocesamiento.
• Compresión de datos.
Regresión predice. PCA organiza información.

## Resumen

• Los datos forman nubes de puntos y suelen contener redundancia.
• Las proyecciones permiten aproximar datos y ordenar la información.
• La ortogonalidad explica el mejor ajuste.
• PCA busca direcciones informativas para describir y comprimir.
• Regresión Lineal busca construir un modelo, en case a datos conocidos,
para predecir nuevos comportamientos.
• La reducción de dimensión es esencial en Ciencia de Datos, facilita
análisis y clasificación.
PCA es una herramienta para descubrir estructura oculta en los datos