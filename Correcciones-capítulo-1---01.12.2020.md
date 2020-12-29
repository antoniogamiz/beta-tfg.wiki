# Capítulo 1: números aleatorios

Introducción: hablar sobra la necesidad de los números aleatorios, usar el artículo de John Von Neumann: proyecto Montecarlo, crear un incertidumbre que tiene un modelo que no sabemos como modelizarlo. Origen del nombre de simulación de Montecarlo.

## 1.1 Noción de secuencia aleatoria

Definición o idea intuitiva de número aleatorio. Después definiciones formales teniendo en cuenta que no solo hay una, así que habrá que poner varias de distintos libros y escoger la que vea conveniente.

En la definición de número aleatorio da igual la uniformidad que cumpla, mientras lo sea. Es decir, no hace falta decir uniforme [0,1] o uniforme [a,b]. Simplemente tienen que ser uniformes en su dominio de definición.

Esa definición no es práctica porque necesitamos un mecanismo que nos de cosas aleatorias. Algunos de esos mecanismos son, por ejemplo, cualquier juego de azar (siempre que sean perfectos, claro). Otra forma de obtener números aleatorios sería mediante la medición de ruidos electrónicos, ya que también se generan de forma independiente e uniforme.

Comentar en la definición de Salmerón lo de que no hace falta que sean [0,1], que lo hace porque luego le hace falta para generar variables aleatorias, ya que las variables aleatorias que genera son transformaciones de esa.

Todos los núemeros que se generen a partir de una formulación matemática no son aleatorios, sino pseudoaleatorios, aunque por abuso del lenguaje se les suele llamar también números aleatorios.

## 2.1 Métodos de generación.

El objetivo de los científicos, como (...) ha sido la obtención de números aleatorios, como se puede ver en el siguiente punto. En los juegos perfectos añadir: como la ruleta que se usó en el proyecto Montercalo (artículo).

En este apartado solo usamos una técnica, la del congruencial, así que hay que borrar lo de las otras técnicas. Los métodos manuales no son técnicas usadas. 

Meter rollo histórico al mismo tiempo que cuento los métodos manuales. Los métodos manuales sí generan números aleatorios, los métodos digitales no. Lo de que no existían ordenadores no es cierto. Existían, pero no eran prácticos. Meter también algún inconveniento de los métodos manuales. Por ejemplo, si usamos métodos de azar, entonces no los puedo reproducir, no puedo hacer contrastes, etc. Estos incovenientes nos llevan a las tablas de números aleatorios. Estas tablas, la de la RAM corporation (la que mide el ruido electrónico, IBM), la del censo, comentar un poquito de esas tablas. Pero esto también tiene unos incovenientes: (...)

Teniendo en cuenta estos incovenientes, se busca otra forma de obtener números que sean uniformes, independientes, que tenga un ciclo de repetición suficiente largo (porque si fueran números aleatorios de verdad no sabría cuando se irían a repetir), que sean reproducibles (ya que si no, no puedo contrastar los problemas). Enumerar la serie de características que le vamos a exigir a los números aleatorios. Muy fáciles de implementar y ocupen poco tiempo de computación (aunque esto esto último ya no es tanto problema). Y ya hablamos de los métodos digitales.

Los métodos digitales responden a una formulación matemática determinística, luego pierden la aleatoriedad. Pero le hemos exigido una serie de propiedades que suple esa pérdida.

### 1.2.2 Metodos digitales: Generadores congruenciales.

A continuación vamos a describir una familia de generadores que han sido muy usados debido a que tienen una teoría muy desarrollada. Además, son muy fáciles de implementar y requieremente muy poca memoria para funcionar. 

#### Linear-feedback shift register generators.

Una vez definimos el LFSR, ahora como en los casos anteriores, lo que nos interesa es saber cuando se va a obtener un periodo maximo en este tipo de secuencias. Y para esto, el estudio se realiza a traves del campo de galois y todo ese rollo. También podemos poner el teorema de galois y referenciarlo. Lo que no sepamos justificar se pone: como dice gentle en tal, etc. Como hay una similitud con los polinomios, m no tiene por qué ser igual a 2 para lo del campo de galois. Se estudian los polinomios asociados a la secuencia. Hay un teorema que dice que si el polinomio es irreducible entonces el periodo es máximo, luego entonces tiene periodo 2^m-1.

- Eliminar la parte del PRNG de linux que no pinta mucho.

# Bugfixes
 
- Bibliografía: usar números para referenciar.
- Numeración de definiciones, teoremas y demases.