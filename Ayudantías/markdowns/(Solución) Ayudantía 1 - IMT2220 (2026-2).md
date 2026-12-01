Cálculo para Ciencia de Datos
(IMT2220)

Ayudantía 1

# Ayudantía 1

## Problema 1
Dos clientes de un banco se representan como vectores (edad, ingreso, gasto, compras):
$$A = (30, 1000, 200, 5), \quad B = (40, 1100, 210, 6).$$
(a) Calcule $d_1(A, B)$, $d_2(A, B)$ y $d_\infty(A, B)$.
(b) ¿Qué variable domina el valor de $d_2(A, B)$? Justifique observando las diferencias coordenada a coordenada.
(c) Sin calcular nada, explique brevemente si normalizar las variables antes de calcular la distancia podría cambiar su respuesta en (b).

**Solución**

(a) Calculamos
$$A - B = (30 - 40, 1000 - 1100, 200 - 210, 5 - 6) = (-10, -100, -10, -1).$$
Luego,
$$d_1(A, B) = |-10| + |-100| + |-10| + |-1|$$
$$= 10 + 100 + 10 + 1$$
$$= 121.$$
$$d_2(A, B) = \sqrt{(-10)^2 + (-100)^2 + (-10)^2 + (-1)^2}$$
$$= \sqrt{100 + 10000 + 100 + 1}$$
$$= \sqrt{10201}$$
$$= 101.$$
$$d_\infty(A, B) = \max(|-10|, |-100|, |-10|, |-1|)$$
$$= \max(10, 100, 10, 1)$$
$$= 100.$$
(b) La variable que domina el valor de $d_2(A, B)$ es el **ingreso**. Si observamos las diferencias al cuadrado coordenada a coordenada, el término del ingreso aporta $10000$ al argumento de la raíz, mientras que la suma del resto de las características aporta apenas $201$.
(c) Sí, cambiaría la respuesta. Al normalizar las variables, todas quedarían en una escala de magnitud comparable (por ejemplo, restando la media y dividiendo por la desviación estándar, como se enseñó en clases). Esto evitaría que la variable ingreso domine la distancia únicamente por poseer la unidad de medida más grande numéricamente.

## Problema 2
Sea $x = (x_1, x_2) \in \mathbb{R}^2$. Demuestre que la función $||\cdot|| : \mathbb{R}^2 \to \mathbb{R}$ dada por
$$||x|| = 2|x_1| + 3|x_2|$$
es una norma.

**Pista:** Verifique cada una de las condiciones que definen a una norma aprovechando las propiedades del valor absoluto.

**Solución**

Verificaremos las tres condiciones que definen a una norma en $\mathbb{R}^2$:
1.  **No negatividad:** Como el valor absoluto cumple $|a| \ge 0$ para todo $a \in \mathbb{R}$, se sigue que $2|x_1| + 3|x_2| \ge 0$.
2.  **Separación:** Probaremos que $||x|| = 0 \Leftrightarrow x = 0$.
    ($\to$) Suponga que $||x|| = ||(x_1, x_2)|| = 0$. Entonces, $2|x_1| + 3|x_2| = 0$. Como ambos términos de la suma son no negativos, la única forma en que sumen cero es que ambos sean cero independientemente. Así, $2|x_1| = 0$ y $3|x_2| = 0$, lo que implica $x_1 = 0$ y $x_2 = 0$, por lo tanto, $x = (0,0)$.
    ($\leftarrow$) Si $x = (x_1, x_2) = (0,0)$, entonces $||x|| = 2|0| + 3|0| = 0$.
3.  **Homogeneidad:** Sea $\lambda \in \mathbb{R}$. Luego,
    $$||\lambda x|| = 2|\lambda x_1| + 3|\lambda x_2| = 2|\lambda| |x_1| + 3|\lambda| |x_2| = |\lambda| (2|x_1| + 3|x_2|) = |\lambda| ||x||.$$
4.  **Desigualdad triangular:** Sean $x, y \in \mathbb{R}^2$. Usando la desigualdad triangular del valor absoluto $(|a+b| \le |a| + |b|)$:
    $$||x + y|| = 2|x_1 + y_1| + 3|x_2 + y_2|$$
    $$\le 2(|x_1| + |y_1|) + 3(|x_2| + |y_2|)$$
    $$= (2|x_1| + 3|x_2|) + (2|y_1| + 3|y_2|)$$
    $$= ||x|| + ||y||$$
Se cumplen todas las condiciones. Por lo tanto, la función es una norma.

## Problema 3
Considere la sucesión $x_k \in \mathbb{R}^2$ dada por
$$x_k = \left(\frac{2k+1}{k}, \frac{(-1)^k}{k}\right).$$
(a) Calcule $x_1, x_2, x_3$ y $x_5$.
(b) Analice el límite de cada coordenada por separado cuando $k \to \infty$.
(c) ¿Converge la sucesión $x_k$? Si es así, indique el valor límite $x^*$.

**Solución**

(a) Evaluando la expresión para $k \in \{1,2,3,5\}$:
*   $x_1 = \left(\frac{2(1)+1}{1}, \frac{(-1)^1}{1}\right) = (3, -1)$.
*   $x_2 = \left(\frac{2(2)+1}{2}, \frac{(-1)^2}{2}\right) = \left(\frac{5}{2}, \frac{1}{2}\right)$.
*   $x_3 = \left(\frac{2(3)+1}{3}, \frac{(-1)^3}{3}\right) = \left(\frac{7}{3}, -\frac{1}{3}\right)$.
*   $x_5 = \left(\frac{2(5)+1}{5}, \frac{(-1)^5}{5}\right) = \left(\frac{11}{5}, -\frac{1}{5}\right)$.
(b) Límite por coordenadas cuando $k \to \infty$:
*   Para la primera coordenada: $\lim_{k \to \infty} \frac{2k+1}{k} = \lim_{k \to \infty} \left(2 + \frac{1}{k}\right) = 2$.
*   Para la segunda coordenada: $\lim_{k \to \infty} \frac{(-1)^k}{k} = 0$.
(c) Dado que ambas coordenadas convergen a límites reales finitos, la sucesión $x_k$ converge y su valor límite es $x^* = (2,0)$.

## Problema 4
Clasifique cada conjunto como abierto, cerrado, acotado y/o compacto. Primero, explique brevemente por qué cree que el conjunto es de cierto tipo. Luego, intente dar una demostración usando los conceptos de bolas y normas.
(a) $A = \{(x, y) \in \mathbb{R}^2 : \sqrt{x^2 + y^2} < 1\}$.
(b) $B = \{(x, y) \in \mathbb{R}^2 : x^2 + y^2 \le 1\}$.
(c) $C = \{(x, y) \in \mathbb{R}^2 : x > 0\}$.

**Pista:** ¿Puede identificar alguno/s de estos conjuntos como bolas abiertas o cerradas para cierta norma en $\mathbb{R}^2$?

**Solución**

(a) $A = \{(x, y) \in \mathbb{R}^2 : \sqrt{x^2 + y^2} < 1\}$:
*   **Es la bola abierta de radio 1 centrada en el origen, $B(0, 1)$, bajo la norma euclidiana $||\cdot||_2$.**
*   **Abierto:** Sí, al ser estrictamente menor que 1, para cada punto del conjunto existe una bola centrada en él contenida en $A$.
*   **Cerrado:** No, no incluye su frontera (por definición de bola abierta).
*   **Acotado:** Sí, por definición de conjunto acotado, tomando $R = 1$, $A \subset B(0, R)$.
*   **Compacto:** No, ya que se requiere que sea cerrado y acotado.
(b) $B = \{(x, y) \in \mathbb{R}^2 : x^2 + y^2 \le 1\}$:
    Note que
    $$B = \{(x, y) \in \mathbb{R}^2 : x^2 + y^2 \le 1\} = \{(x, y) \in \mathbb{R}^2 : \sqrt{x^2 + y^2} \le 1\}.$$
    Así que $B$ es la bola cerrada de radio 1 centrada en el origen, $\overline{B}(0, 1)$, bajo la norma euclidiana $||\cdot||_2$.
*   **Abierto:** No.
*   **Cerrado:** Sí, contiene a todos sus puntos límites (incluye la frontera donde $x^2 + y^2 = 1$).
*   **Acotado:** Sí, la distancia al origen está acotada por 1.
*   **Compacto:** Sí, al ser cerrado y acotado.
(c) $C = \{(x, y) \in \mathbb{R}^2 : x > 0\}$:
*   **Abierto:** Sí. Si tomamos cualquier punto $x = (x_0, y_0) \in C$, la bola abierta, $B(x, R)$, con radio $R = \frac{x_0}{2} > 0$ está completamente contenida en $C$.
*   **Cerrado:** No, su frontera (el eje $y$) no está en $C$.
*   **Acotado:** No, existen puntos en $C$ con norma arbitrariamente grande. Otra manera de verlo es que, si fuera acotado, existiría un número $R$ tal que $C \subset B(0, R)$. Sin embargo, el vector $x = (2R, 2R)$ no está en $B(0, R)$, así que no se puede tener que $B(0, R)$ acote a $C$. Por lo tanto, $C$ no es acotado.
*   **Compacto:** No, al no ser ni cerrado ni acotado.

## Problema 5
Dos usuarios de una plataforma de streaming calificaron 4 películas (en una escala de 0 a 5):
Usuario A: $a = (4, 4, 2, 0)$
Usuario B: $b = (2, 2, 1, 0)$
(a) Calcule la similitud coseno entre $a$ y $b$.
(b) Calcule la distancia euclidiana $||a - b||_2$.
(c) A partir de (a) y (b), explique por qué la similitud coseno es más adecuada que la distancia euclidiana para comparar el «gusto» de dos usuarios que califican con distinta «intensidad».

**Solución**

(a) Similitud coseno:
$$\text{CosSim}(a, b) = \frac{(a, b)}{||a||_2 ||b||_2}$$
$$(a, b) = 4(2) + 4(2) + 2(1) + 0 = 8 + 8 + 2 = 18.$$
$$||a||_2 = \sqrt{4^2 + 4^2 + 2^2 + 0} = \sqrt{16 + 16 + 4} = \sqrt{36} = 6.$$
$$||b||_2 = \sqrt{2^2 + 2^2 + 1^2 + 0} = \sqrt{4 + 4 + 1} = \sqrt{9} = 3.$$
$$\Rightarrow \text{CosSim}(a, b) = \frac{18}{6 \cdot 3} = \frac{18}{18} = 1.$$
(b) Distancia euclidiana: $||a - b||_2$.
$$a - b = (4 - 2, 4 - 2, 2 - 1, 0) = (2, 2, 1, 0).$$
$$||a - b||_2 = \sqrt{2^2 + 2^2 + 1^2 + 0} = \sqrt{4 + 4 + 1} = \sqrt{9} = 3.$$
(c) **Interpretación:** La similitud coseno permite aislar el componente direccional (el patrón de gustos) del componente de magnitud (la escala o intensidad con que se califica). Dado que las calificaciones del Usuario A son exactamente el doble que las del Usuario B ($a = 2b$), ambos guardan estrictamente las mismas proporciones de preferencia relativas. La similitud coseno detecta esto y arroja un valor de 1 (máxima similitud). La distancia euclidiana es sujeta a la diferencia de magnitud, arrojando una separación de 3, lo cual opacaría la equivalencia en los patrones de «gusto».

## Problema 6
Sea $u = (3, 4)$ una dirección (no unitaria) obtenida como «dirección principal» a partir de datos de (altura, peso) ya centrados. Sea $x = (6, -3)$ el dato centrado de una estudiante.
(a) Calcule $\text{proj}_u(x) = \frac{(x,u)}{||u||^2} u$.
(b) Calcule el vector de error $e = x - \text{proj}_u(x)$.
(c) Verifique, calculando el producto interno correspondiente, que $e$ y $u$ son ortogonales.
(d) En el contexto de PCA, ¿qué representa $e$? ¿Qué le gustaría que ocurriera con $\sum_i ||e_i||^2$ al sumar sobre todos los estudiantes, y por qué?

**Solución**

(a)
$$\text{proj}_u(x) = \frac{(x,u)}{||u||^2} u$$
$$(x, u) = 6(3) + (-3)(4) = 18 - 12 = 6$$
$$||u||^2 = 3^2 + 4^2 = 9 + 16 = 25$$
$$\text{proj}_u(x) = \frac{6}{25} (3, 4) = \left(\frac{18}{25}, \frac{24}{25}\right)$$
(b) Vector de error:
$$e = x - \text{proj}_u(x)$$
$$e = (6, -3) - \left(\frac{18}{25}, \frac{24}{25}\right) = \left(\frac{6 \cdot 25 - 18}{25}, \frac{-3 \cdot 25 - 24}{25}\right) = \left(\frac{150 - 18}{25}, \frac{-75 - 24}{25}\right) = \left(\frac{132}{25}, -\frac{99}{25}\right)$$
(c) Producto interno $(e, u)$:
$$(e, u) = \left(\frac{132}{25}\right)(3) + \left(-\frac{99}{25}\right)(4) = \frac{396}{25} - \frac{396}{25} = 0.$$
Se verifica que son ortogonales.
(d) **Interpretación:** En PCA, $e$ es el error de «comprimir» $x$ mediante su proyección sobre la dirección principal $u$. Es por esto que nos gustaría que $\sum_i ||e_i||^2$ fuese mínimo, pues esto también equivaldrá a que $u$ contenga la mayor variabilidad de los datos, o bien, la mayor cantidad de información posible.

## Problema Propuesto 1
Recuerde que, para dos vectores $x, y \in \mathbb{R}^n$,
$$\text{CosSim}(x, y) = \frac{(x, y)}{||x||_2 ||y||_2} = \cos(\theta),$$
para algún valor de $\theta \in [0, \pi]$.
Responda:
(a) Si $\text{CosSim}(x, y) = 1$, ¿cómo se comparan las direcciones de $x$ y de $y$? Es decir, ¿cuál es el valor posible de $\theta \in [0, \pi]$?
(b) Si $\text{CosSim}(x, y) = -1$, ¿cómo se comparan las direcciones de $x$ y de $y$?
(c) Si $\text{CosSim}(x, y) = 0$, ¿cómo se comparan las direcciones de $x$ y de $y$?
(d) Si $\text{CosSim}(x, y) = \sqrt{2}/2$, ¿cómo se comparan las direcciones de $x$ y de $y$?

## Problema Propuesto 2
Sea $||\cdot|| : \mathbb{R}^n \to \mathbb{R}$ una norma. Demuestre que
$$d(x, y) = ||x - y||$$
para cualesquiera $x, y \in \mathbb{R}^n$
es una métrica.

**Pista:** Recuerde las condiciones con las que se define una norma y úselas para demostrar cada propiedad de la definición de métrica.

**Nota**
¡Observe que con este ejercicio se prueba que toda norma induce una métrica!
