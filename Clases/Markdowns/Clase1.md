# Clase 1: Datos como vectores y Distancias

Cálculo para Ciencia de Datos
Capítulo 1. Geometría y Distancias en $\mathbb{R}^{n}$.

## ¿Por qué estudiar distancias?

La mayoría de los algoritmos de Ciencia de Datos necesitan comparar
observaciones.
Ejemplos:
• Sistemas de recomendación.
• Detección de fraude.
• Clasificación de imágenes.
• Reconocimiento de voz.
• Clustering.
Pregunta fundamental:
¿Cuando dos observaciones son similares?

## Los datos como puntos en $\mathbb{R}^{n}$

Un registro con n variables puede verse como un vector
Ejemplo:
$x=(x_{1},...,x_{n})$
$x=(25,750,120,4)$
donde las coordenadas representan respectivamente:
edad,
• ingreso mensual,
• gasto promedio,
• número de compras.
Cada cliente corresponde a un punto de $\mathbb{R}^{4}$. La distancia entre puntos mide
similitud. Asumimos que:
Clientes cercanos =
Perfiles similares

## Distancia Euclídea

Dados
definimos
$x=(x_{1},...,x_{n})$
$y=(y_{1},...,y_{n})$
$d(x,y)=\sqrt{\sum_{i=1}^{n}(x_{i}-y_{i})^{2}}$
Es la distancia habitual de la geometría.

## Ejemplo

Sean
$x=(1,2)$
$y=(4,6)$
Entonces
$d(x,y)=\sqrt{(4-1)^{2}+(6-2)^{2}}$
$=\sqrt{9+16}$
$=5$

## Ejemplo de Ciencia de Datos

Dos clientes:
La distancia es
$A=(25,700,120,4)$
$B=(28,800,150,4)$
$d(A,B)=\sqrt{3^{2}+100^{2}+30^{2}+0^{2}}$
$=\sqrt{10.909}pprox104,45$
La diferencia en ingresos domina la distancia.

## Un problema importante

Supongamos:
$A=(25,700,120,4)$
$B=(28,800,150,4)$
Las escalas son distintas:
• Edad: 20-70
• Ingreso mensual: miles
• Gasto promedio: cientos
• Compras: 0-20
¿Es razonable comparar distancias sin normalizar?

## Normalización

Una estrategia habitual consiste en normalizar, es decir centrarlas y
escalarlas usando
$z_{i}=rac{x_{i}-\mu_{i}}{\sigma_{i}}$
donde $\mu_{i}$ es un promedio de esa variable y $\sigma_{i}$ su desviación standard. Cada
variable queda centrada y escalada.
Ventajas:
• Evita que una variable domine.
• Mejora la comparación de los datos.
• Es muy útill para aplicaciones como clustering por ejemplo.

## Definición de distancia

Una función
$d:\mathbb{R}^{n}	imes\mathbb{R}^{n}ightarrow\mathbb{R}$
es una métrica si satisface las siguientes propiedades:
Positividad.
2
Separación.
3 Simetría.
Desigualdad triangular.

## Positividad

Para todo
se cumple
$x,y\in\mathbb{R}^{n}$
$d(x,y)\ge0$.
Las distancias nunca son negativas.
Interpretación:
una separación física no puede ser negativa.
Eduardo Cerpa (UC)
Cálculo para Ciencia de Datos
2do semestre 2026
11/35

## Separación

Para todo
se tiene
si y sólo si
$x,y\in\mathbb{R}^{n}$
$d(x,y)=0$
$x=y$ .
Dos observaciones distintas siempre tienen distancia estrictamente positiva.
Si dos elementos están a distancia cero, entonces son el mismo elemento.

## Simetría

Para todo
se tiene
$x,y\in\mathbb{R}^{n}$
$d(x,y)=d(y,x)$.
La distancia desde Santiago a Valparaíso coincide con la distancia desde
Valparaíso a Santiago.
Eduardo Cerpa (UC)
Cálculo para Ciencia de Datos
2do semestre 2026
13/35

## Desigualdad triangular

Para todo
se tiene
Interpretación:
$x,y,z\in\mathbb{R}^{n}$
$d(x,z)\le d(x,y)+d(y,z)$
El camino directo nunca es más largo que un recorrido con escalas.
Es una de las propiedades fundamentales de la geometría.

## Distancia Manhattan

Definición:
$d_{1}(x,y)=\sum_{i=1}^{n}|x_{i}-y_{i}|$
Ejemplo:
$x=(1,2)$
Eduardo Cerpa (UC)
$y=(4,6)$
$d_{1}(x,y)=7$
Cálculo para Ciencia de Datos
2do semestre 2026
15/35

## Interpretación Manhattan

Representa movimientos horizontales y verticales.
Se utiliza en:
• Optimización.
• Está asociada a soluciones con datos dispersos (muchas coordenadas
nulas).
• Procesamiento de texto.
Muy utilizada en Machine Learning.
Eduardo Cerpa (UC)
Cálculo para Ciencia de Datos
2do semestre 2026
16/35

## La distancia Manhattan: el problema del taxista

Queremos ir del punto A al punto B minimizando la distancia Manhattan.
ATENCIÓN: la ruta más corta no es única!
Ruta 2
Ruta 3
Ruta 1
Las tres rutas tienen longitud
$d_{1}(A,B)=|6-1|+|4-1|=5+3=8$.
Por lo tanto son todas óptimas para la distancia Manhattan.
Eduardo Cerpa (UC)
Cálculo para Ciencia de Datos
2do semestre 2026
17/35

## Ejemplo Optimización con diferentes distancias

Problema: Encontrar el vector (x, y) del plano más pequeño posible tal que
entre sus coordenadas se cumpla la relación
$x-2y+4=0$
Planteamiento: Hay que minimizar la distancia del punto (x, y) al origen,
respetando la relación entre sus coordenadas.
Solución:
El vector (0, 2) si usamos la distancia Manhattan.
• el vector $(-4/5,8/5)$ si usamos la distancia Euclídea.

## Distancia Manhattan

y
$x-2y+4=0$
$p=(0,2)$
$p=(0,2)$
X
El rombo más pequeño toca la recta en un vértice.

## Distancia Euclídea

y
$x-2y+4=0$
$p=(-rac{4}{5},rac{8}{5})$
→X
La solución es el punto donde el círculo centrado en el origen es tangente a
la recta.
$p=(-rac{4}{5},rac{8}{5})$
$||p||_{2}=rac{4}{\sqrt{5}}$
Eduardo Cerpa (UC)
Cálculo para Ciencia de Datos
2do semestre 2026
20/35

## Distancia Chebyshev

$d_{\infty}(x,y)=max_{i}|x_{i}-y_{i}|$
Ejemplo:
$x=(1,4,8)$
$y=(3,10,9)$
$d_{\infty}(x,y)=6$

## Distancia de Minkowski

Definición general:
Casos particulares:
$p=1$ Manhattan.
• $p=2$ Euclidea.
$pightarrow\infty$ Chebyshev.
$d_{p}(x,y)=(\sum_{i=1}^{n}|x_{i}-y_{i}|^{p})^{1/p}$

## Comparación de distancias

Para
$x=(1,2)$
$y=(4,6)$
obtenemos
$d_{1}(x,y)=7$
$d_{2}(x,y)=5$
$d_{\infty}(x,y)=4$
La elección de la distancia afecta los resultados del análisis.

## Aplicación: Un problema de clasificación

Supongamos que observamos clientes de un banco.
Cada cliente se describe mediante:
(edad, ingreso)
Además sabemos si contrató o no un producto financiero. Llamamos etiqueta
a las opciones SI y NO. Cada cliente tiene una etiqueta.
Edad
| Ingreso
| Contrata
25
| 700
| Sí
30
| 900
| Sí
55
| 600
| No
60
| 500
| No
Pregunta:
¿Qué ocurre con un nuevo cliente? ¿Podemos predecir su etiqueta?
Eduardo Cerpa (UC)
Cálculo para Ciencia de Datos
2do semestre 2026
24/35

## Interpretación geométrica

Cada cliente es un punto del plano.
Rojo: No contrata.
Azul: Sí contrata.
Aparece un nuevo cliente
$x=(35,800)$
¿Cómo decidir su clase?

## Algoritmo k-NN

Aplicamos el algoritmo k-NN, cuyo nombre viene por k Nearest Neighbors o k
vecinos más cercanos.
Principio fundamental:
Observaciones parecidas tienen comportamientos parecidos
Pasos:
Calcular distancias.
Buscar los k vecinos más cercanos.
3 Elegir la etiqueta más repetida en ese grupo.
La clasificación depende completamente de la geometría, la que a su vez
depende de la distancia que utilicemos.

## Interpretación geométrica de k-NN

Edad
$x_{nuevb}$
Rojo: No contrata.
Azul: Sí contrata.
El punto negro corresponde a un
nuevo cliente.
Si usamos:
$k=3$
los tres vecinos más próximos son
azules.
Por lo tanto:
Ingreso
# Clase = Sí


## ¿Qué hace realmente k-NN?

•
$d_{1}$
$d_{3}$
$d_{2}$
=
$d_{4}$
$d_{i}=d(x_{nuevo},x_{i})$
El algoritmo calcula todas las distancias, las ordena y selecciona las más
pequeñas.

## ¿Qué ocurre al cambiar k?

Valor de k
$k=1$
$k=3$
$k=5$
Efecto
Muy sensible al ruido
Clasificación más estable
Mayor suavizado
Puede perder la estructura local
k muy grande
Regla práctica:
$kpprox\sqrt{N}$
como punto de partida experimental.

## Ejemplo completo

Nuevo cliente:
$x=(35,800)$
Distancias a los registros:
Cliente
| Clase
| Distancia
(30,900)
| Sí
| 100.1
(25,700)
| Sí
| 100.5
(55,600)
| No
| 201.0
(60,500)
| No
| 301.0
Los tres vecinos más cercanos son:
Mayoría:
(Sí, Sí, No)
Sí

## ¿Por qué importa la distancia?

Mismo conjunto de datos.
Podemos usar:
• Distancia Euclídea.
• Distancia Manhattan.
• Distancia Chebyshev.
Los vecinos más cercanos pueden cambiar.
Entonces:
La geometría determina la clasificación

## El problema de las escalas

Supongamos dos variables:
• Edad: entre 20 y 80.
• Ingreso: entre 300 y 3000.
La diferencia en ingresos domina todas las distancias.
Consecuencia:
La edad prácticamente desaparece del análisis.
Por eso normalizamos antes de aplicar k-NN.

## Interpretación matemática

k-NN supone implícitamente que las etiquetas varían suavemente de un
punto a otro.
Es decir:
puntos cercanos en el espacio de características tienden a pertenecer a la
misma clase.
Si esta hipótesis no es válida, k-NN suele funcionar mal.

## k-NN y la maldición de la dimensionalidad

Cuando la dimensión aumenta, todos los puntos parecen igualmente lejanos.
Supongamos que lanzamos 1000 puntos aleatorios en $[0,1]^{n}$.
Dimensión
| Distancia mínima
| Distancia máxima
2
| 0.05
| 1.20
| 10
0.70
| 1.80
100
| 3.70
| 4.30
1000
| 12.7
| 13.1
Entonces la noción de "vecino cercano" pierde significado en alta dimensión.
Esta es una de las razones por las que usamos otros métodos como Análisis
de Componente Principal (PCA).

## Resumen

• Representamos datos mediante vectores de $\mathbb{R}^{n}$.
• Introdujimos distancias.
• Las distancias miden similitud.
• Existen distintas métricas.
• La normalización es fundamental.
Introdujimos k-NN, que depende fuertemente de la geometría.
Los algoritmos comienzan con una noción de distancia.
Eduardo Cerpa (UC)
Cálculo para Ciencia de Datos
2do semestre 2026
35/35