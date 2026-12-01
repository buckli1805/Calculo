Tutoría PIMU
Cálculo II (MAT1620)
Tutoría 10: Regla de la cadena

# Tutoría 10: Regla de la cadena

Kev
kevin.cardemil@uc.cl

**NOTA**
En la tutoría 10, como ejercicio introductorio, se solicitó calcular las derivadas que se presentan como problema en este documento. Durante el desarrollo de la sesión se presentaron diversas dudas que esperan ser cubiertas en el documento presente.

## Problema
Sea $u = f(x, y)$ una función continua en $\mathbb{R}^2$, con $x = x(s, t)$ y $y = y(s, t)$ (es decir, $x$ y $y$ son funciones de $s$ y $t$). Encuentre expresiones para:
(a) $\frac{\partial^2 u}{\partial s^2}$
(b) $\frac{\partial^2 u}{\partial t^2}$

## Solución
Se calculará primero $\frac{\partial^2 u}{\partial s^2}$. Observe que
$$ \frac{\partial^2 u}{\partial s^2} = \frac{\partial}{\partial s} \left( \frac{\partial u}{\partial s} \right) $$
Así, primero se calculará $\frac{\partial u}{\partial s}$. Por regla de la cadena,
$$ \frac{\partial u}{\partial s} = \frac{\partial u}{\partial x} \frac{\partial x}{\partial s} + \frac{\partial u}{\partial y} \frac{\partial y}{\partial s} $$
Luego,
$$ \frac{\partial^2 u}{\partial s^2} = \frac{\partial}{\partial s} \left( \frac{\partial u}{\partial x} \frac{\partial x}{\partial s} + \frac{\partial u}{\partial y} \frac{\partial y}{\partial s} \right) \quad (1) $$
Por linealidad de la derivada $\rightarrow = \frac{\partial}{\partial s} \left( \frac{\partial u}{\partial x} \frac{\partial x}{\partial s} \right) + \frac{\partial}{\partial s} \left( \frac{\partial u}{\partial y} \frac{\partial y}{\partial s} \right)$

Ahora, se calcula el primer término $\left( \frac{\partial}{\partial s} \frac{\partial u}{\partial x} \frac{\partial x}{\partial s} \right)$. Para ello, se usa regla del producto y resulta que

RECUERDE: $w = \frac{\partial u}{\partial x}$ es función de $x$ y de $y$, es decir $w = w(x, y)$.
$$ \frac{\partial}{\partial s} \left( \frac{\partial u}{\partial x} \frac{\partial x}{\partial s} \right) = \left( \frac{\partial}{\partial s} \frac{\partial u}{\partial x} \right) \frac{\partial x}{\partial s} + \frac{\partial u}{\partial x} \frac{\partial}{\partial s} \left( \frac{\partial x}{\partial s} \right) \quad (2) $$
¡La derivada $\left( \frac{\partial}{\partial s} \frac{\partial u}{\partial x} \right)$ se puede calcular teniendo en cuenta que $\frac{\partial u}{\partial x}$ es una función de $x$ y de $y$! (Si duda de lo anterior, calcule $\frac{\partial u}{\partial x}$ si $u = x^2 e^y$. Aún cuando $x$ y $y$ son funciones de $s$ y de $t$, $u$ continúa siendo directamente una función de $x$ y de $y$.) Ahora, defina $w = \frac{\partial u}{\partial x}$ y derive
$$ \frac{\partial}{\partial s} \left( \frac{\partial u}{\partial x} \right) = \frac{\partial}{\partial s} [w(x, y)] = \frac{\partial w}{\partial x} \frac{\partial x}{\partial s} + \frac{\partial w}{\partial y} \frac{\partial y}{\partial s} \quad (3) $$
Seguidamente, resta cambiar la $w$ por su definición dada. De esta manera, se produce
$$ \frac{\partial}{\partial s} \left( \frac{\partial u}{\partial x} \right) = \frac{\partial}{\partial x} \left( \frac{\partial u}{\partial x} \right) \frac{\partial x}{\partial s} + \frac{\partial}{\partial y} \left( \frac{\partial u}{\partial x} \right) \frac{\partial y}{\partial s} $$
$$ = \frac{\partial^2 u}{\partial x^2} \frac{\partial x}{\partial s} + \frac{\partial^2 u}{\partial y \partial x} \frac{\partial y}{\partial s} \quad (4) $$
Es de notar que, en el último paso, se «unieron» las derivadas, pues la variable de derivación (la que se encuentra abajo, en el «denominador») es del mismo tipo (ya que $x$ es una variable de tipo intermedia y $y$ también).

A continuación, para calcular la derivada $\frac{\partial}{\partial s} \left( \frac{\partial x}{\partial s} \right)$ (de la Ecuación 2) se reitera el último paso descrito: sólo basta con notar que en el «denominador» de las derivadas se tiene al mismo tipo de variable (en este caso, la variable de derivación de $\frac{\partial}{\partial s}$ es $s$ y de $\frac{\partial x}{\partial s}$ también es $s$ y ambas son de tipo independiente) y, de este modo, simplemente se «unen» las derivadas, resultando
$$ \frac{\partial}{\partial s} \left( \frac{\partial x}{\partial s} \right) = \frac{\partial^2 x}{\partial s^2} \quad (5) $$
Observe que cuando se calculó la derivada de la Ecuación 3 se usó la regla de la cadena porque las variables de derivación (las que están en el «denominador» [como se mencionó]) eran de distinto tipo ($s$ es de tipo independiente y $x$ es de tipo intermedio [Si le genera dudas esto, revise la Figura 1 al final del documento.]).

Ahora, sólo resta reemplazar la Ecuación 3 y la Ecuación 5 en la Ecuación 2 para obtener que
$$ \frac{\partial}{\partial s} \left( \frac{\partial u}{\partial x} \frac{\partial x}{\partial s} \right) = \left( \frac{\partial^2 u}{\partial x^2} \frac{\partial x}{\partial s} + \frac{\partial^2 u}{\partial y \partial x} \frac{\partial y}{\partial s} \right) \frac{\partial x}{\partial s} + \frac{\partial u}{\partial x} \frac{\partial^2 x}{\partial s^2} $$
$$ = \frac{\partial^2 u}{\partial x^2} \left( \frac{\partial x}{\partial s} \right)^2 + \frac{\partial^2 u}{\partial y \partial x} \frac{\partial y}{\partial s} \frac{\partial x}{\partial s} + \frac{\partial u}{\partial x} \frac{\partial^2 x}{\partial s^2} \quad (6) $$
A continuación, para terminar de calcular la derivada de la Ecuación 1 se debe calcular $\frac{\partial}{\partial s} \left[ \frac{\partial u}{\partial y} \frac{\partial y}{\partial s} \right]$. Vea que esta derivada es igual a la ya calculada para la Ecuación 2, sólo que en vez de $x$ se tiene una $y$, por lo que se puede esperar que el resultado sea el de la Ecuación 6, sólo que con $x$ y $y$ intercambiadas. Intente el paso a paso ya hecho y obtendrá que
$$ \frac{\partial}{\partial s} \left[ \frac{\partial u}{\partial y} \frac{\partial y}{\partial s} \right] = \frac{\partial^2 u}{\partial y^2} \left( \frac{\partial y}{\partial s} \right)^2 + \frac{\partial^2 u}{\partial x \partial y} \frac{\partial x}{\partial s} \frac{\partial y}{\partial s} + \frac{\partial u}{\partial y} \frac{\partial^2 y}{\partial s^2} \quad (7) $$
Para terminar, sume la Ecuación 6 y la Ecuación 7 para obtener, finalmente, que
$$ \frac{\partial^2 u}{\partial s^2} = \frac{\partial^2 u}{\partial x^2} \left( \frac{\partial x}{\partial s} \right)^2 + \frac{\partial^2 u}{\partial y \partial x} \frac{\partial y}{\partial s} \frac{\partial x}{\partial s} + \frac{\partial u}{\partial x} \frac{\partial^2 x}{\partial s^2} $$
$$ + \frac{\partial^2 u}{\partial y^2} \left( \frac{\partial y}{\partial s} \right)^2 + \frac{\partial^2 u}{\partial x \partial y} \frac{\partial x}{\partial s} \frac{\partial y}{\partial s} + \frac{\partial u}{\partial y} \frac{\partial^2 y}{\partial s^2} \quad (8) $$
$$ = \frac{\partial^2 u}{\partial x^2} \left( \frac{\partial x}{\partial s} \right)^2 + \frac{\partial^2 u}{\partial y^2} \left( \frac{\partial y}{\partial s} \right)^2 + 2 \frac{\partial^2 u}{\partial x \partial y} \frac{\partial x}{\partial s} \frac{\partial y}{\partial s} + \frac{\partial u}{\partial x} \frac{\partial^2 x}{\partial s^2} + \frac{\partial u}{\partial y} \frac{\partial^2 y}{\partial s^2} $$
¡Pruebe a hacer el mismo desarrollo, pero para $\frac{\partial^2 u}{\partial t^2}$!

Monstruoso.

```mermaid
graph TD
    U(u = f(x,y)) --> X(x)
    U --> Y(y)
    X --> S1(s)
    X --> T1(t)
    Y --> S2(s)
    Y --> T2(t)

    subgraph Variables intermedias
        X
        Y
    end

    subgraph Variables independientes
        S1
        T1
        S2
        T2
    end
```
Figura 1: Diagrama de árbol de las dependencias entre funciones y variables
