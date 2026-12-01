# Clase 5: Concepto de límite y continuidad

Cálculo para Ciencia de Datos
Capítulo 2. Funciones de varias variables.

## ¿Qué hemos aprendido hasta ahora?

En la clase anterior vimos que:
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

## Volvamos a la regresión lineal

Vimos que si consideremos los datos
(1,2), (2,3), (3,5)
entonces la recta dada por la regresión lineal viene dada por
$y=rac{3}{2}x+rac{1}{3}$
Esta recta representa un modelo construido a partir de observaciones.
Supongamos que hay un error pequeño en los datos y tenemos
(1,2), (2,3),
(3,5.01)
o un error mayor en los datos y tenemos
(1,2),
(2,3),
(3,3)
¿Cómo cambian las rectas?

## Una perturbación pequeña

6
y
- Original
--
$(3,5)ightarrow(3,5.01)$
5
3
2
1
+
+
X
1
2 3
Original:
$y=rac{3}{2}x+rac{1}{3},$
Las dos rectas son prácticamente indistinguibles.
Perturbada: $y=1.505x+0.3267$
Eduardo Cerpa (UC)
Cálculo para Ciencia de Datos
2do semestre 2026
$5/23$

## Una perturbación más importante

6
Y
- Original
- $(3,5)ightarrow(3,3)$
5
4+
3
2
1
+
+
X
1
2
3
Original:
$y=rac{3}{2}x+rac{1}{3},$
La perturbación produce un cambio visible en el modelo.
Perturbada:
$y=rac{1}{2}x+rac{5}{3}$
Eduardo Cerpa (UC)
Cálculo para Ciencia de Datos
2do semestre 2026
$6/23$

## La noción de estabilidad

Pequeños cambios en los datos deberían producir pequeños cambios en la
respuesta. O dicho de otra manera:
Datos parecidos deberían producir respuestas parecidas.
¿Cómo formalizar esta idea?
Necesitamos una herramienta matemática que nos permita describir lo que
ocurre cuando una entrada se acerca a otra. La noción fundamental es límite.
Eduardo Cerpa (UC)
Cálculo para Ciencia de Datos
2do semestre 2026
7/23

## Recordatorio: límite en una variable

En cálculo en una variable estudiamos expresiones como
$lim_{xightarrow a}f(x)$ .
Interpretación:
¿Qué ocurre con los valores de la función f cuando x se aproxima a a?
Aparece la noción de límites laterales y sabemos que el límite existe si y solo
si los dos siguientes límites existen y coinciden:
$lim_{xightarrow a^{+}}f(x)&y~lim_{xightarrow a^{-}}f(x)$
Ejemplo: El $lim_{xightarrow0}|x|$ existe pero $lim_{xightarrow0}sgn(x)$ no existe. El
tampoco existe.
$lim_{xightarrow0}rac{1}{x}$
Debemos obtener el mismo límite sin importar cómo nos acerquemos al valor
indicado para x.

## La novedad de trabajar en $\mathbb{R}^{n}$ con $n>1$.

Consideremos funciones escalares de dos variables
$f:\mathbb{R}^{2}ightarrow\mathbb{R}$
$y(x_{0},y_{0})\in\mathbb{R}^{2}$. Queremos estudiar qué pasa con la cantidad $f(x,y)$ cuando
(x, y) están cerca de $(x_{0},y_{0})$, lo que denotamos
$lim_{(x,y)ightarrow(x_{0},y_{0})}f(x,y).$
Aparece una gran dificultad: hay infinitas formas de acercarse a $(x_{0},y_{0})$,
como lo grafica el siguiente dibujo que muestra distintos caminos para
acercarse a (0,0).
y
Podemos aproximarnos al origen
mediante:
• la curva azul $(x<0,y=0),$
• la curva roja $(x=0,y<0)$,
X
• la curva verde
$(x<0,y=x)$
la curva morada $(x<0,y=x^{2})$
o cualquier otra curva.

## Primer ejemplo

Consideremos
Queremos estudiar
$f(x,y)=rac{x^{2}-y^{2}}{x^{2}+y^{2}}.$
$lim_{(x,y)ightarrow(0,0)}f(x,y)$ .
Camino 1. Tomando $y=0$, vemos que $f(x,0)=1~y$ por tanto
$lim_{xightarrow0}f(x,0)=1$ .
Camino 2. Tomando $x=0$ , vemos que $f(0,y)=-1y$ por tanto
$lim_{xightarrow0}f(0,y)=-1$ .
Dos trayectorias producen dos resultados distintos. Por lo tanto
$lim_{(x,y)ightarrow(0,0)}rac{x^{2}-y^{2}}{x^{2}+y^{2}}$
no existe.
Eduardo Cerpa (UC)
Cálculo para Ciencia de Datos
2do semestre 2026
10/23

## Otro ejemplo

Consideremos
Queremos estudiar
$f(x,y)=rac{xy}{x^{2}+y^{2}}.$
$lim_{(x,y)ightarrow(0,0)}f(x,y)$
Camino 1. Tomando $y=x$, vemos que $f(x,x)=1/2~y$ por tanto
$lim_{xightarrow0}f(x,x)=1/2.$
Camino 2. Tomando $y=-x$, vemos que $f(x,-x)=-1/2~y$ por tanto
$lim_{xightarrow0}f(x,-x)=-1/2$ .
Dos trayectorias producen dos resultados distintos. Por lo tanto
$lim_{(x,y)ightarrow(0,0)}rac{xy}{x^{2}+y^{2}}$
no existe.
Eduardo Cerpa (UC)
Cálculo para Ciencia de Datos
2do semestre 2026
11/23

## Ejemplo muy importante

Supongamos que estudiamos todas las rectas $y=mx.$ Si todas producen el
mismo resultado, ¿podemos concluir que el límite existe?
Queremos estudiar
Si tomamos cualquier recta
tanto
$lim_{(x,y)ightarrow(0,0)}rac{x^{2}y}{x^{4}+y^{2}}.$
$y=mx$, tenemos que $f(x,mx)=rac{mx}{x^{2}+m^{2}}$ Por lo
$lim_{xightarrow0}f(x,mx)=0$ .
PERO si tomamos $y=x^{2}$, entonces
$f(x,x^{2})=rac{x^{4}}{x^{4}+x^{4}}=rac{1}{2}.$
Conclusión: el límite no existe. No basta con chequear todas las rectas!
Eduardo Cerpa (UC)
Cálculo para Ciencia de Datos
2do semestre 2026
12/23

## Ejercicio

Ver que el límite
$lim_{(x,y)ightarrow(0,0)}rac{sin(x+y)}{(x+3y)}$
depende del camino que tomemos.
Eduardo Cerpa (UC)
Cálculo para Ciencia de Datos
2do semestre 2026
13/23

## Definición de límite

• (Función escalar) Sea $f:D\subset\mathbb{R}^{n}ightarrow\mathbb{R}$ $L\in\mathbb{R}$. Diremos que
$lim_{xightarrow x_{0}}f(x)=L$
si para toda sucesión $x_{n}$ que converge a $x_{0}$ tenemos que $f(x_{n})$ converge
a L.
• (Función vectorial) Sea $f:D\subset\mathbb{R}^{n}ightarrow\mathbb{R}^{m}y~L\in\mathbb{R}^{m}$. Donde denotamos
$f_{i}$ con $i=1,...,m$ a las coordenadas de la función  y $L_{i}$ con
$i=1,...,m$ las coordenadas del vector L. Diremos que
$lim_{xightarrow x_{0}}f(x)=L$
si para toda sucesión $x_{n}$ que converge a $x_{0}$ tenemos que $f(x_{n})$ converge
a L. Equivalentemente, podemos pedir que para todo i tengamos
$lim_{xightarrow x_{0}}f_{i}(x)=L_{i}$
Eduardo Cerpa (UC)
Cálculo para Ciencia de Datos
2do semestre 2026
14/23

## Definición de continuidad

Sea $f:D\subset\mathbb{R}^{n}ightarrow\mathbb{R}^{m}$ y $x_{0}\in D$ Diremos que f es continua en $x_{0}$ si
$lim_{xightarrow x_{0}}f(x)=f(x_{0}).$
Esto quiere decir dos cosas: que el límite existe y que coincide con $f(x_{0})$.
• Equivalentemente podemos pedir que todas las funciones $f_{i}$ con
$i=1,...,m$ (las coordenadas de la función f) sean continuas en $x_{0}$.

## Ejemplo de función continua

Consideremos la función escalar de dos variables
$f(x,y)=x^{2}+y^{2}$
Podemos convencernos que si
$(x,y)ightarrow(a,b)$
entonces
$f(x,y)ightarrow a^{2}+b^{2}$.
Esto ocurre para cualquier (a, b) que tomemos. Esta función es un polinomio
cuadrático en dos variables. Los polinomios en general son continuos.
Eduardo Cerpa (UC)
Cálculo para Ciencia de Datos
2do semestre 2026
16/23

## Ejemplo de función continua

También podemos considerar la función gaussiana
$f(x,y)=e^{-(x^{2}+y^{2})}$
qua aparece frecuentemente en:
• estadística;
machine learning;
• procesamiento de señales.
Es una composición de funciones continuas (polinomio cuadrático en dos
variables y la función exponencial). Es una función continua.
Eduardo Cerpa (UC)
Cálculo para Ciencia de Datos
2do semestre 2026
17/23

## Funciones discontinuas

Aprovechemos el ejemplo que ya vimos anteriormente. Si consideramos la
función escalar de dos variables definida por partes como
$f(x,y)=rac{x^{2}-y^{2}}{x^{2}+y^{2}}$ si $(x,y)
e(0,0)$.
$f(0,0)=2$
Vemos que su dominio es todo $\mathbb{R}^{2}$ pero no es continua en
(0,0).
Esto ocurre ya que el límite no existe. OJO: el límite en (0,0) podría existir
pero no coincidir con $f(0,0)$. En ese caso tampoco sería continua.
Eduardo Cerpa (UC)
Cálculo para Ciencia de Datos
2do semestre 2026
18/23

## Operaciones que preservan continuidad

Si fy g son funciones escalares continuas en $x_{0}$, entonces:
• $f+g$,
$f-g$,
• fg,
• $\lambda f$ (con $\lambda\in\mathbb{R})$,
también son continuas en $x_{0}$.
Si además, $g(x_{0})
e0$, entonces $f/g$ también es continua en
$x_{0}$.
Eduardo Cerpa (UC)
Cálculo para Ciencia de Datos
2do semestre 2026
19/23

## Teorema de Weierstrass

Como ya hemos visto, muchos problemas relevantes se plantean como un
problema de minimización de funciones de varias variables. El siguiente
resultado permite asegurar que esos extremos (mínimos o máximos) existen,
incluso sin haberlos encontrado.
TEOREMA: Sea $f:D\subset\mathbb{R}^{n}ightarrow\mathbb{R}$ una función continua. Sea $K\subset D$ un
conjunto compacto, es decir cerrado y acotado. Entonces existe $x_{m}\in K$
$x_{M}\in K$ tales que
$min_{x\in K}f(x)=f(x_{m})$
$max_{x\in K}f(x)=f(x_{M})$
Llamamos $x_{m}$ el mínimo de f en $K~y~x_{M}$ el máximo de f en K.

## Ejemplo

Estudiemos la función escalar de dos variables
en el dominio
$f(x,y)=x^{2}+y^{2}$
$D=\{(x,y):1\le x^{2}+y^{2}\le4\}$
La función es continua y el dominio D es compacto. Por lo tanto, el Teorema
de Weierstrass me asegura que la función alcanza su mínimo y máximo en el
conjunto D.
$x^{2}+y^{2}=1$
En este caso es fácil darse cuenta que el mínimo se alcanza en cualquier
punto del círculo y el máximo se alcanza en cualquier punto del
círculo $x^{2}+y^{2}=4$ Los valores mínimo y máximo respectivamente son 1 y 4.
Eduardo Cerpa (UC)
Cálculo para Ciencia de Datos
2do semestre 2026
21/23

## Resumen

• Es relevante tener propiedades de estabilidad en nuestros algoritmos, es
decir, que pequeñas perturbaciones en Is datos no impliquen grandes
cambios en el resultado.
• Aparece el concepto de límite en varias variables.
• En varias variables hay que considerar infinitas trayectorias.
• Los límites son más delicados que en una variable.
• Dos trayectorias distintas pueden producir límites distintos.
• Verificar únicamente rectas puede ser insuficiente.
• La continuidad exige que el límite exista y coincida con el valor de la
función.
• La continuidad permite asegurar en muchos casos la existencia de
mínimos o máximos para funciones cuando están definidas en dominios
compactos.
Teniendo el concepto de límite y continuidad, podemos pasar a derivar.

## Repaso de planos en $\mathbb{R}^{3}$

Para lo que viene en el curso debemos saber:
• visualizar un plano,
• describirlo en su forma cartesiana, su forma normal y su forma
paramétrica,
• pasar de una de estas formas a otra.
Ejemplo: Analizar el plano de ecuación cartesiana
$2x+3y-z=2$
describiéndolo en forma normal y paramétrica.