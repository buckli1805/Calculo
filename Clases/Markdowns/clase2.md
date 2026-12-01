# Clase 2: Normas, Producto Interno y Ángulos

Cálculo para Ciencia de Datos
Capítulo 1. Geometría y Distancias en $\mathbb{R}^{n}$.

## ¿Qué hemos aprendido hasta ahora?

En la clase anterior:
• Representamos datos mediante vectores de $\mathbb{R}^{n}.$
• Introdujimos distancias.
• Las distancias miden similitud.
Existen distintas métricas.
• La normalización es fundamental.
Introdujimos k-NN, que depende fuertemente de la geometría.
Pregunta nueva:
¿Podemos medir similitud usando direcciones en lugar de distancias?

## La noción de longitud

Para un vector
la norma euclídea se define como
Interpretación:
$x=(x_{1},...,x_{n})\in\mathbb{R}^{n}$,
$||x||_{2}=\sqrt{x_{1}^{2}+\cdot\cdot\cdot+x_{n}^{2}}.$
$||x||_{2}=$ longitud del vector, como lo conocemos hasta ahora.
Así como definimos distintas distancias, definiremos distintas formas de
medir longitud.
Eduardo Cerpa (UC)
Cálculo para Ciencia de Datos
2do semestre 2026
092
4/31

## Definición de norma

Una norma es una función
$||\cdot||:\mathbb{R}^{n}ightarrow\mathbb{R}$
1
tal que:
Es positiva, es decir, $||x||\ge0$
2
Separa puntos, es decir, $||x||=0\iff x=0$
3 Es homogénea, es decir, $||\lambda x||=|\lambda|||x||$ para todo $\lambda\in\mathbb{R}$
Cumple con la desigualdad triangular
$||x+y||\le||x||+||y||$

## Norma Euclídea

Ejemplo:
$||x||_{2}=\sqrt{\sum_{i=1}^{n}x_{i}^{2}}$
$x=(3,4)$
$||x||_{2}=5$
Corresponde al teorema de Pitágoras.

## Norma Manhattan

Ejemplo:
$||x||_{1}=\sum_{i=1}^{n}|x_{i}|$
$x=(2,-3,5)$
$||x||_{1}=2+3+5=10$
Eduardo Cerpa (UC)
Cálculo para Ciencia de Datos
2do semestre 2026
7/31

## Norma Infinito

$||x||_{\infty}=max_{i}|x_{i}|$
Ejemplo:
$x=(2,-7,5)$
$||x||_{\infty}=7$
Importa solamente la coordenada dominante.

## Bolas Cerradas

La geometría depende de la norma. Dada una norma $||\cdot||$ se define la bola
cerrada de radio R y con centro en $\hat{x}$ como:
$\overline{B}(\hat{x},R)=\{x\in\mathbb{R}^{n}$, tal que $||x-\hat{x}||\le R\}$
Usando distintas normas vemos que el conjunto
$\overline{B}_{1}(\hat{x},R)=\{x\in\mathbb{R}^{n}$, tal que $||x-\hat{x}||_{1}\le R\}$
determina un rombo; el conjunto
$\overline{B}_{2}(\hat{x},R)=\{x\in\mathbb{R}^{n}$, tal que $||x-\hat{x}||_{2}\le R\}$
determina un círculo; y el conjunto
$\overline{B}_{\infty}(\hat{x},R)=\{x\in\mathbb{R}^{n}$ tal que $||x-\hat{x}||_{\infty}\le R\}$
determina un cuadrado.
La misma noción de tamaño produce geometrías diferentes.

## Bolas Cerradas

$\overline{B}_{1}(0,R)$

## Norma Manhattan

$\overline{B}_{2}(0,R)$
Norma euclídea
$\overline{B}_{\infty}(0,R)$
Norma máximo
Eduardo Cerpa (UC)
Cálculo para Ciencia de Datos
2do semestre 2026
10/31

## Bolas Abiertas

La geometría depende de la norma. Dada una norma $||\cdot||$ se define la bola
abierta de radio R y con centro en $\hat{x}$ como:
$B(\hat{x},R)=\{x\in\mathbb{R}^{n}$, tal que $||x-\hat{x}||<R\}$
Usando distintas normas vemos que el conjunto
$B_{1}(\hat{x},R)=\{x\in\mathbb{R}^{n}$, tal que $||x-\hat{x}||_{1}<R\}$
determina un rombo; el conjunto
$B_{2}(\hat{x},R)=\{x\in\mathbb{R}^{n}$, tal que $||x-\hat{x}||_{2}<R\}$
determina un círculo; y el conjunto
$B_{\infty}(\hat{x},R)=\{x\in\mathbb{R}^{n}$, tal que $||x-\hat{x}||_{\infty}<R\}$
determina un cuadrado.
Se puede obtener como la respectiva Bola Cerrada, quitándole la frontera.

## Convergencia y Nociones Topológicas

¿Por qué estudiar convergencia?
Muchos algoritmos generan una sucesión de vectores $x_{0}$, $x_{1}$, x2,..., que se
aproximan a la solución buscada.
Ejemplos:
• Descenso de gradiente.
• Regresión logística.
• Redes neuronales.
• Métodos iterativos.
Pregunta fundamental:
Existe un vector $x^{*}$ tal que $x_{k}$ se parezca a $x^{*}$ cuando k sea grande?

## Una sucesión de puntos

Considere
Entonces
$x_{k}=(rac{1}{k},rac{2}{k})$
$x_{1}=(1,2)$
Los puntos se acercan al origen.
$x_{2}=(rac{1}{2},1)$
$x_{5}=(rac{1}{5},rac{2}{5})$
Eduardo Cerpa (UC)
Cálculo para Ciencia de Datos
2do semestre 2026
13/31

## Definición de Convergencia

Consideremos una sucesión de vectores $x_{k}$ en $\mathbb{R}^{n}$ y otro vector $x^{*}$ en $\mathbb{R}^{n}$.
Decimos que $x_{k}$ converge a $x^{*}$ cuando k tiende a infinito si existe una norma
tal que la sucesión de números reales $||x_{k}-x^{*}||$ converge a 0 cuando k
tiende a infinito.
Si esto sucede, lo denotamos $x_{k}ightarrow x^{*}$ .
Podemos escribir que $x_{k}ightarrow x^{*}$ si
$orall\epsilon>0$,  , $orall k\ge K$, $||x_{k}-x^{*}||\le\epsilon$
Interpretación: La distancia entre $x_{k}y~x^{*}$ se hace arbitrariamente pequeña
si elegimos k suficientemente grande. Si $x^{*}$ representa la solución óptima a
un problema y $x_{k}$ son soluciones aproximadas dadas por ejemplo por un
método iterativo, la convergencia nos asegura que podemos aproximar esta
solución tan bien como queramos si somos pacientes y realizamos una
cantidad suficiente de iteraciones.
Eduardo Cerpa (UC)
Cálculo para Ciencia de Datos
2do semestre 2026
14/31

## Convergencia y bolas

A partir del índice
$N=4$,
todos los puntos de la sucesión permanecen dentro de la bola
$B(x^{*},\epsilon)$.
Eduardo Cerpa (UC)
Cálculo para Ciencia de Datos
2do semestre 2026
15/31

## Convergencia con oscilaciones

$x_{k}ightarrow x^{*}$
aunque la trayectoria oscila alrededor de la solución. Esto es típico en
muchos algoritmos de optimización.
Eduardo Cerpa (UC)
Cálculo para Ciencia de Datos
2do semestre 2026
16/31

## Propiedades de Convergencia

Consideremos una sucesión $x_{k}\in\mathbb{R}^{n}$ que luce como
Entonces se demuestra que
Se tiene
$x_{k}=(x_{1}^{k},...,x_{n}^{k})$.
$x_{k}ightarrow x^{*}$ si y sólo si $x_{i}^{k}ightarrow x_{i}^{*}$ para todas las coordenadas.
• Si la sucesión converge para una norma en $\mathbb{R}^{n}$, entonces converge para
cualquier norma en $\mathbb{R}^{n}$.
ATENCIÓN: Esto último se tiene ya que en $\mathbb{R}^{n}$ y más generalmente en todo
espacio vectorial de dimensión finita, todas las normas son equivalentes. Es
decir, si $||\cdot||_{a}y||\cdot||_{b}$ son dos normas en $\mathbb{R}^{n}$ entonces existen constantes
$C_{1},C_{2}>0$ tales que
$orall x\in\mathbb{R}^{n}$, $C_{1}||x||_{a}\le||x||_{b}\le C_{2}||x||_{a}$
Eduardo Cerpa (UC)
Cálculo para Ciencia de Datos
2do semestre 2026
17/31

## Conjuntos cerrados y abiertos

Sea $A\subset\mathbb{R}^{n}$ un subconjunto.
• El conjunto A es cerrado si toda sucesión que vive en A y que es
convergente, tiene también su límite en A.
• El conjunto A es abierto si su complemento, es decir $\mathbb{R}^{n}ackslash A$, es cerrado.
Equivalentemente podemos decir que A es abierto si para cada punto $\hat{x}\in A$,
existe un $R>0$ tal que
$B(\hat{x},R)\subset A$
Idea intuitiva: El conjunto A es abierto si cada vez que estamos en A,
podemos movernos un poco sin salirnos del conjunto.

## Conjuntos acotados y compactos

Sea $A\subset\mathbb{R}^{n}$ un subconjunto.
• El conjunto A es acotado si existe R tal que $A\subset B(0,R)$.
• El conjunto A es compacto si es cerrado y acotado a la vez.
Una propiedad fundamental de los conjuntos compactos es que si tengo una
sucesión que vive en un conjunto compacto, entonces necesariamente existe
una subsucesión que converge a un punto en el compacto.
Eduardo Cerpa (UC)
Cálculo para Ciencia de Datos
2do semestre 2026
19/31

## Definición de Producto interno

Dados dos vectores x, $y\in\mathbb{R}^{n}$, definimos el producto interno entre ellos como
$\langle x,yangle=\sum_{i=1}^{n}x_{i}y_{i}.$
Ejemplo:
$x=(1,2,3)$
$y=(2,4,1)$
$\langle x,yangle=1\cdot2+2\cdot4+3\cdot1=13$.
Eduardo Cerpa (UC)
Cálculo para Ciencia de Datos
2do semestre 2026
20/31

## Propiedades de Producto Interno

Dados vectores $x,y,z\in\mathbb{R}^{n}$ y dado $\lambda\in\mathbb{R}$, tenemos las siguientes
propiedades:
[Simetría] $\langle x,yangle=\langle y,xangle$
[Distributiva] $\langle x+y,zangle=\langle x,zangle+\langle y,zangle$
[Homogeneidad] $\langle\lambda x,yangle=\lambda\langle x,yangle$
[Positividad] $\langle x,xangle\ge0$

## Producto interno y longitud

Observemos que dado cualquier vector $x\in\mathbb{R}^{n}$, tenemos que
y por lo tanto
$\langle x,xangle=x_{1}^{2}+\cdot\cdot\cdot+x_{n}^{2}$
$||x||_{2}=\sqrt{\langle x,xangle}.$
Toda la geometría euclídea se construye a partir del producto interno.
Eduardo Cerpa (UC)
Cálculo para Ciencia de Datos
2do semestre 2026
22/31

## Desigualdad de Cauchy-Schwarz y ángulo

Para todo vector $x,y\in\mathbb{R}^{n}$ se tiene que
$|\langle x,yangle|\le||x||_{2}||y||_{2}$
Es uno de los resultados fundamentales de Álgebra Lineal.
Esto permite hacer el símil de $\mathbb{R}^{2}$ para mayores dimensiones y poder definir el
ángulo entre vectores:
$cos(	heta)=rac{\langle x,yangle}{||x||_{2}||y||_{2}}.$
La desigualdad de Cauchy-Schwarz garantiza que el coseno del ángulo
siempre está entre -1 y 1.
Interpretación:
$	hetapprox0^{\circ}=0$ rad: muy similares.
• $	hetapprox90^{\circ}=\pi/2$ rad : independientes.
$	hetapprox180^{\circ}=\pi$ rad : opuestos.
Eduardo Cerpa (UC)
Cálculo para Ciencia de Datos
2do semestre 2026
23/31

## Ejemplo

Sean
$x=(1,0)$
$y=(0,1)$
Entonces
$\langle x,yangle=0$
y
$cos(	heta)=0$.
Por lo tanto
$	heta=90^{\circ}=\pi/2$ rad.
Eduardo Cerpa (UC)
Cálculo para Ciencia de Datos
2do semestre 2026
24/31

## Vectores ortogonales

Dos vectores x, $y\in\mathbb{R}^{n}$ son ortogonales si
$\langle x,yangle=0$.
Interpretación en Ciencia de Datos:
• Información independiente.
• Variables no correlacionadas.
Dirección de error mínima.
Eduardo Cerpa (UC)
Cálculo para Ciencia de Datos
2do semestre 2026
25/31

## Un ejemplo

y
$v=(-1,2)$
$u=(4,2)$
X
$\langle u,vangle=4(-1)+2(2)=0$
Aunque no coinciden con los ejes coordenados, los vectores siguen siendo
ortogonales.

## Problema de las magnitudes

Considere
$x=(5,4,1,0)$
$y=(10,8,2,0)$
La distancia euclídea no es cero.
Sin embargo ambos vectores tienen exactamente la misma dirección.
Eduardo Cerpa (UC)
Cálculo para Ciencia de Datos
2do semestre 2026
27/31

## Similitud coseno

Definimos
Para los vectores
tenemos
$CosSim(x,y)=rac{\langle x,yangle}{||x||_{2}||y||_{2}}.$
$x=(5,4,1,0)$
$y=(10,8,2,0)$
$CosSim(x,y)=1$.
Ambos usuarios presentan el mismo patrón de comportamiento.

## Aplicación: Sistemas de recomendación

Consideremos que estamos en una situación en donde podemos caracterizar
un usuario de una plataforma usando 5 atributos. Estos podrían indicar en
una escala del 0 al 10 sus gustos por distintos géneros de ficción por ejemplo.
Usuario 1:
(5,4,0,0,1)
Usuario 2:
$(10,8,0,0,2)$
La similitud coseno detecta que tienen gustos prácticamente idénticos si nos
restringimos a la tarea de ofrecerle algún material audiovisual de acuerdo a
sus preferencias.
Esta herramienta estuvo en la base de muchos sistemas de recomendación
clásicos.

## Aplicación: Recuperación de documentos

Representemos un documento mediante frecuencias de palabras. En este
caso cada documento tiene asociado un vector de $\mathbb{R}^{n}$ cuyas coordenadas
indican la frecuencia de aparición de ciertas palabras:
$x=(x_{1},...,x_{n})$
donde
$x_{i}=$ frecuencia de la palabra i.
Documentos semejantes tendrán ángulos pequeños.
Ejemplo:
Documento A: (20, 15, 10)
Documento B: (40, 30, 20)
La similitud coseno vale 1. El tamaño de ambos textos es distinto pero el
contenido relativo debe ser similar.

## Resumen

• Las normas miden tamaño.
• Convergencia y nociones topológicas.
• El producto interno mide alineamiento.
• Los ángulos describen similitud.
• La similitud coseno ignora escalas.
Recomendadores utilizan estas propiedades.
En Ciencia de Datos, la dirección suele ser más importante que la longitud.
Eduardo Cerpa (UC)
Cálculo para Ciencia de Datos
2do semestre 2026
092
31/31