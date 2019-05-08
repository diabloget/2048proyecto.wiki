Los algoritmos más complicados son el de movimiento, la condición de derrota al quedarse sin posibilidad de movimiento y el traductor.

### Movimiento
La función de movimiento fue definida de forma individual para cada dirección, es decir, cada dirección tiene su propia función de movimiento. La razón de que explique todas a la vez es que la lógica empleada en una se usa en todas las demás direcciones.
Si usamos como ejemplificación la de la derecha que fue la primera en crearse, tenía como objetivo en cada una de las filas empezar por la columna número 2 (de 0 a 3) y verificar la tercera para ver si el número en ella era igual, 0 o diferente al de la columna 2. Luego continuaba con la columna 1 y 0 al final, pero no era tan simple como repetir el procedimiento de la columna 2, mientras más atrás estuviese la columna, más posiciones debía verificar y cada verificación había que hacerla en ordenes específicos para evitar algún movimiento erróneo. Usando la columna 0 como ejemplo; ésta debía verificar si las tres columnas al frente de sí eran 0, si la última era diferente de 0 debía verificar si eran iguales o distintas (Mientras que la columna 1 y 2 fuesen 0, claramente). En caso de suceder que la tercera columna no era igual y además era distinta de 0, debía de verificar si las dos siguientes eran 0 o si la número 2 era igual o distinta de 0, con el fin de aplicar la misma lógica que cuando eran 3 las columnas que se verificaban. Al final es tan simple como que verifique además el que tiene enfrente con la misma lógica que se ha aplicado en el resto de columnas.
Para los movimientos que no expliqué, la lógica entera es la misma, pero los valores que se usan para definir columnas y filas se van cambiando recursivamente en un orden distinto, es decir, el argoritmo que se encarga de la dirección hacia arriba debe de verificar de primero la fila 1 y compararla con la fila 0, luego el valor de fila va aumentando y al llegar a 4, que no existe en la matriz, se reinicia pero con un [0] que empezará con la siguiente columna [2].

Explicación simple de lo que hace movimiento enfocado a la derecha:
![Explicación simple de lo que hace movimiento enfocado a la derecha](https://github.com/diabloget/2048proyecto/blob/master/WhatsApp%20Image%202019-05-07%20at%2010.04.07%20PM.jpeg)

### Condicional de Derrota al quedarse sin movimientos disponibles
Se intentó de varias formas simples, pero al ver que ninguna funcionaba por algún error tonto, decidí que mejor la programaba de alguna forma más tediosa con el fin de que funcionase sí o sí.
El algoritmo en palabras simples lo único que hace es ir verificando si un número en cualquier parte del tablero puede sumarse o moverse hacia los números que tiene al lado. Lo que hace dificil al proceso antes mencionado es que, dependiendo el lugar del tablero en el que esté el número que se está verificando, necesita verificar los números que tienen al rededor; es decir, las esquinas todas verifican posiciones distintas, la primera esquina superior izquierda del tablero verificaría el número que tiene a la derecha y el número que tiene abajo, mientras que la esquina superior derecha verifica el número que tiene a la izquierda y abajo, incluso se podría mencionar que los cuatro números que se encuentran en el centro del cuadrado verifican todos la mismas direcciones entre sí, es decir, cualquiera de ellos verificará arriba, abajo, derecha y izquierda. Los laterales y el techo/base verifican posiciones opuestas según si es el lateral derecho o izquierdo a la vez que si es el techo o la base. El argorítmo terminará al llegar a la esquina inferior derecha y llamando a un pequeño ayudante al que nombré gameover, el cual si revise un valor True de la función anterior, nos terminará el juego dándonos la puntuación y la opción de volver al inicio.

La siguiente imagen explica como es que se da la verificación de cada valor mediante flechas.
![Imagen de direcciones en derrota 1](https://github.com/diabloget/2048proyecto/blob/master/WhatsApp%20Image%202019-05-07%20at%201ss0.04.07%20PM.jpeg)

### Traductor.
No es que fuese especialmente difícil, pero requería de un valor de base a traducir que lo definiría el usuario y luego llamara auxiliares otras 2 auxiliares recursivos según la base escogida, cambiando cada valor de una nueva matriz o el verdadero tablero definida como "n". Todo con el plan de no cambiar la matriz "m" que es la principal y dañar el funcionamiento del juego. 
Si recibía la base hexadecimal que es de las más "complicadas de traducir", tan solo llamaba un auxiliar que se encargaba de usar un pequeño argorítmo de traducción recursivo, o sea, la recursividad es para ir moviéndose dentro de la matriz y para cambiar cada valor nada más a el último auxiliar que es el traductor literal de hexadecimal, cambiando valor por valor y luego retornando n cuando las columnas llegan a 4.
Para no dejar sin explicar el traductor real; éste recibe un número cualquiera y de forma recursiva lo va dividiendo entre 16 de forma que el resultado sea entero y menor a 16, para que siga dividiendo el cociente entre 16 y al final, empezando desde el último resultado hasta llegar al primero que se obtuvo y definiéndolos como letras si son iguales o mayores a 10. 
En el caso de los demás traductores la lógica es igual pero ignora el definir como letras ya que no se encuentran en su base. 

La última función auxiliar usada en el ejemplo, recibiendo 2048 para traducirlo a base hexadecimal.
![Base hexa ejemplo ](https://github.com/diabloget/2048proyecto/blob/master/WhatsApp%20Image%202019-05-07%20at%2010.43.04%20PM.jpeg)

### El resto de algoritmos
En su mayoría son muy simples o usan bibliotecas externas para simplificarlos, como el Thread para la función de segundos límite o condición de derrota número 2, también para los números aleatorios generados en cada movimiento o al inicio usan la biblioteca random. 


 