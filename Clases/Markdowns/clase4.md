# Clase 4: Gráficas y Geometría

Cálculo para Ciencia de Datos
Capítulo 2. Funciones de Varias Variables.

## ¿Qué hemos aprendido hasta ahora?

En las tres primeras clases:
• Los vectores pueden representar datos.
• Existen distintas nociones de distancia y normas (tamaño).
• Tenemos nociones de convergencia y conjuntos con distintas
características.
• El producto interno mide alineamiento.
• Los ángulos describen similitud, la similitud coseno ignora escalas.
• La ortogonalidad y la proyección son relevantes para descubrir
estructuras de datos.
• Naturalmente aparecen funciones que dependen de varias variables.
• Hay métodos de Ciencia de Datos que requieren optimizar esas
funciones.
Pregunta nueva:
¿Cómo estudiar funciones de varias variables?
¿Por qué estudiar funciones de varias variables?
Muchos fenómenos dependen simultáneamente de varias cantidades.
Ejemplos:
• Precio de una vivienda (entrega un número real).
• Consumo energético (entrega un número real).
• Dirección del viento (entrega un vector).
• Probabilidad de fraude (entrega un número real entre 0 y 1).
Varias entradas (variables independientes) producen una respuesta o salida
de varias componentes (variables dependientes).
Variable 1
Salida 1
Variable 2
Función
Variable 3
Variable 4
Salida 2
Ejemplo: precio de una vivienda
El precio de una vivienda podría depender de tres variables:
$m=$ metros cuadrados
$h=$ habitaciones
$a=$ antigüedad
Entonces podríamos pensar en el precio como una función
$P=P(m,h,a)$
La salida es un número real que representa el precio.
Definición
Sean n, m números enteros $y~D\subset\mathbb{R}^{n}$. Una función de varias variables es
una aplicación
$f:D\subset\mathbb{R}^{n}ightarrow\mathbb{R}^{m}$
en donde a cada vector
$x=(x_{1},...,x_{n})\in D$
le corresponde un único vector
$f(x)\in\mathbb{R}^{m}$.
• Diremos que f es una función escalar si $m=1$ Si $m>1$ diremos que es
una función vectorial.
• Al conjunto D le llamamos dominio de la función.
• Al conjunto
$f(D)=\{y\in\mathbb{R}^{m}$ tales que $\exists x\in D$ con $f(x)=y\}$
le llamamos recorrido de la función.
Gráfica de una función
Si tenemos una función escalar
se define su gráfico como
$f:D\subset\mathbb{R}^{n}ightarrow\mathbb{R}$
$Graf(f)=\{(x,f(x))\in\mathbb{R}^{n+1}con~x\in D\}$
En el caso $n=2$ podemos hacer una representación del $Graf(f)$ en un
gráfico tridimensional.
Ejemplo $f(x,y)=x^{2}+y^{2}$.
2
Z
Eduardo Cerpa (UC)
Cálculo para Ciencia de Datos
5
y
2do semestre 2026
7/28
Más ejemplos
Veamos ejemplos de gráficos de funciones usando GeoGebra.
Herramientas para entender los gráficos
Una función de dos variables
$f:\mathbb{R}^{2}ightarrow\mathbb{R}$
asigna una altura $f(x,y)$ a cada punto $(x,y)$ del plano.
El gráfico lo podemos visualizar como una superficie en el espacio
tridimensional definida por la ecuación
$z=f(x,y)$.
La comprensión geométrica de esta superficie será fundamental para
estudiar continuidad, derivadas parciales y gradientes.
Eduardo Cerpa (UC)
Cálculo para Ciencia de Datos
2do semestre 2026
9/28
¿Cómo visualizar una superficie?
Una estrategia natural es realizar cortes.
Es la misma idea utilizada en:
• tomografías,
resonancias magnéticas,
• mapas topográficos.
Los cortes transforman un problema tridimensional en curvas más fáciles de
analizar.
Ejemplo de corte transversal: fijamos $x=1$
Consideremos
Si fijamos
obtenemos
$f(x,y)=x^{2}+y^{2}$.
$x=1$,
$z=f(1,y)=1+y^{2}$ .
La superficie se convierte en una parábola.
2
Eduardo Cerpa (UC)
Cálculo para Ciencia de Datos
2do semestre 2026
11/28
Ejemplo de corte transversal: fijamos $y=2$
Para la misma función
Si fijamos
obtenemos
$f(x,y)=x^{2}+y^{2}$.
$y=2$,
$z=x^{2}+4$
Nuevamente aparece una parábola.
2
2
y
Eduardo Cerpa (UC)
Cálculo para Ciencia de Datos
2do semestre 2026
12/28
Otra herramienta: las curvas de nivel
Además de cortes verticales, podemos preguntarnos, dado un $c\in\mathbb{R}$, cuáles
puntos (x, y) satisfacen $f(x,y)=c$
Esto equivale a preguntarnos qué puntos del plano son los que les
corresponde una altura c en la superficie definida por la función f.
A ese conjunto, definido por
$\{(x,y)\in\mathbb{R}^{2}$ tales que
$f(x,y)=c\}$
se le llama curva de nivel c de la función.
El nombre es bien utilizado en
descripciones topográficas 2D de un
terreno con diferentes alturas.
CURVAS DE NIVEL
3429
2418
3400
Las curvas de nivel son una herramienta
fundamental en topografía, ya que permiten
representar la forma del terreno mediante
lineas que conectan puntos de igual altitud
3470
3470
3460
3450
3440
3430
3420
3410
3400
3460
3450
3440
3430
Eduardo Cerpa (UC)
Cálculo para Ciencia de Datos
2do semestre 2026
13/28
Curvas de nivel: ejemplo 1
Consideremos la función dada por
$f(x,y)=3x+5y$.
De Álgebra Lineal sabemos que su gráfico $z=f(x,y)$ es un plano inclinado
de ecuación cartesiana $3x+5y-z=0$ .
Las curvas de nivel son
$3x+5y=c$
es decir, son rectas paralelas en el plano XY de pendiente $-3/5$.
Eduardo Cerpa (UC)
Cálculo para Ciencia de Datos
2do semestre 2026
14/28
Curvas de nivel: ejemplo 1
y
X
Cada recta $y=-3/5x+c/5$ corresponde a puntos (x, y) del dominio en
donde la función alcanza el mismo valor c.
Curvas de nivel: ejemplo 2
Consideremos de nuevo la función
$f(x,y)=x^{2}+y^{2}$.
Fijemos $c=4y$ encontremos la curva de nivel. Debemos encontrar los (x, y)
tales que $f(x,y)=4,$ es decir tale que
$x^{2}+y^{2}=4$
Entonces vemos que la curva de nivel es una circunferencia centrada en el
origen de radio 2.
Podemos ver más generalmente que:
• Dado $c>0$, la curva de nivel será una circunferencia centrada en el
origen de radio $\sqrt{c}.$
• Dado $c=0$, la curva de nivel corresponde al origen..
• Dado $c<0$, la curva de nivel es el conjunto vacío.
Eduardo Cerpa (UC)
Cálculo para Ciencia de Datos
2do semestre 2026
16/28
Familia de curvas de nivel del ejemplo 2
$f(x,y)=x^{2}+y^{2}$.
y
Cada circunferencia corresponde a una altura distinta.
Eduardo Cerpa (UC)
Cálculo para Ciencia de Datos
X
2do semestre 2026
17/28
Curvas de nivel: ejemplo 3
Consideremos de nuevo la función
$f(x,y)=\sqrt{x^{2}+y^{2}}.$
Fijemos $c=4y$ encontremos la curva de nivel. Debemos encontrar los (x, y)
tales que $f(x,y)=4,$ es decir tale que
$\sqrt{x^{2}+y^{2}}=4$ .
Elevando al cuadrado vemos que la curva de nivel es una circunferencia
centrada en el origen de radio 4.
Podemos ver más generalmente que:
• Dado $c>0$, la curva de nivel será una circunferencia centrada en el
origen de radio c.
• Dado $c=0$, la curva de nivel corresponde al origen..
Dado $c<0$, la curva de nivel es el conjunto vacío.
Eduardo Cerpa (UC)
Cálculo para Ciencia de Datos
2do semestre 2026
18/28
Familia de curvas de nivel del ejemplo 3
$f(x,y)=\sqrt{x^{2}+y^{2}}.$
y
Cada circunferencia corresponde a una altura distinta.
Eduardo Cerpa (UC)
Cálculo para Ciencia de Datos
X
2do semestre 2026
19/28
ALERTA
Las curvas de nivel por sí solas NO permiten deducir exactamente el gráfico
de una función.

## Ejercicio

$f(x,y)=e^{-(x^{2}+y^{2})}.$
Considere la función
Encuentre sus curvas de nivel.
Eduardo Cerpa (UC)
Cálculo para Ciencia de Datos
2do semestre 2026
21/28
Cortes transversales y curvas de nivel
Existen diversas formas complementarias de obtener información de una
función de dos variables:
La superficie $z=f(x,y)$.
2
Los cortes verticales $(x=c\circ y=c)$.
3 Las curvas de nivel $(z=c)$.
Cada representación muestra información diferente de la misma función.
Ejemplo 4: Regresión lineal
Dado un conjunto de puntos en el plano $(x_{i},y_{i})$, queremos generar un modelo
$y=ax+b$
que haga la mejor predicción posible de valores de y, dados nuevos valores
para x. Debemos así encontrar los valores para (a, b) que minimicen la
función de pérdida
$L(a,b)=\sum_{i=1}^{n}(y_{i}-(ax_{i}+b))^{2}.$
Esta es una función L de dos variables (a, b).
¿Cómo es el gráfico? ¿Podemos deducir si este problema tiene
efectivamente un solo mínimo?
Ejemplo 4: Regresión lineal
Desarrollando llegamos a
$L(a,b)=a^{2}(\Sigma x_{i}^{2})+nb^{2}+2ab(\Sigma x_{i})-2a(\Sigma x_{i}y_{i})-2b(\Sigma y_{i})+(\Sigma y_{i}^{2})$
Busquemos sus curvas de nivel c. Debemos resolver
$a^{2}(\Sigma x_{i}^{2})+nb^{2}+2ab(\Sigma x_{i})-2a(\Sigma x_{i}y_{i})-2b(\Sigma y_{i})+(\Sigma y_{i}^{2})=c$
Usando un approach de geometría analítica podemos ver que si
$4(\sum x_{i})^{2}-4n\sum x_{i}^{2}<0$
entonces la curva es una elipse. Esto se cumple ya que siempre tenemos
$(\sum x_{i})^{2}<n\sum x_{i}^{2}$
Como tenemos un término cruzado sabemos que son elipses rotadas.
Además, no están centradas en el origen. Nos podemos convencer que el
mínimos es único y que se alcanza en el centro de las elipses.
Eduardo Cerpa (UC)
Cálculo para Ciencia de Datos
2do semestre 2026
24/28
Ejemplo 4: Regresión lineal
Consideremos los datos
(1,2),
(2,3),
(3,5).
Queremos ajustar una recta
$y=ax+b$.
La función de pérdida es
Por lo tanto
$L(a,b)=\sum_{i=1}^{3}(y_{i}-(ax_{i}+b))^{2}.$
$L(a,b)=(2-a-b)^{2}+(3-2a-b)^{2}+(5-3a-b)^{2}$
1-3
Ejemplo 4: Regresión lineal
Al expandir los cuadrados obtenemos
$L(a,b)=14a^{2}+12ab+3b^{2}-46a-20b+38$ .
Observamos la aparición del término 12ab.
Este término mezcla simultáneamente los
parámetros a y b.
Usando por ahora geometría analítica
podemos encontrar los centros de las
curvas de nivel (elipses rotadas) y ver que
estos son $a=3/2$ y $b=1/3$.
El análisis de curvas de nivel, junto con el
comportamiento de la función, nos permite
estar seguro que hemos encontrado el
mínimo de la función de pérdida.
b
سلان
a
Ejemplo 4: Regresión lineal
Dados los tres datos, el mejor modelo lineal que andamos buscando viene dado por
$y=rac{3}{2}x+rac{1}{3}.$
9
6
(2,3)
(1,2)
2
(3,5)
$y=rac{3}{2}x+rac{1}{3}$
Datos
0
0
0.5
1
1.5
2
2.5
3
3.5
X
Eduardo Cerpa (UC)
Cálculo para Ciencia de Datos
2do semestre 2026
27/28

## Resumen

• Muchos modelos de Ciencia de Datos usan funciones $f:\mathbb{R}^{n}ightarrow\mathbb{R}$
• Funciones de varias variables modelan fenómenos complejos. Pueden
ser escalares o vectoriales.
• El dominio contiene las entradas posibles.
• El recorrido contiene las salidas posibles.
• Tenemos el concepto de gráfico para estas funciones.
• Las funciones de dos variables generan superficies.
• Las curvas de nivel y los cortes transversales permiten entender el
gráfico de funciones.
• Podemos resolver el problema de la Regresión Lineal usando curvas de
nivel (y geometría analítica).
PREGUNTA:
Los datos siempre pueden tener errores. ¿Estos afectan significativamente el
resultado y la aplicación de nuestros métodos? Esto está ligado al fenómeno
de continuidad.