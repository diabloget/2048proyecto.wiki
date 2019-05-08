Programar una imitación del juego 2048 ya existente pero añadiéndole algunas características específicas y personalizando ligeramente la forma en la que se presenta cada una de sus características.
2048 tiene como objetivo sumar el número 2048 en cualquier parte de su tablero, para ello apenas empezar nos aparecerán un par de números que pueden ser el 2 o el 4, con una mayor probabilidad de que sea el 2 el que aparezca. Para jugar debemos usar las flechas ubicadas en el extremo inferior derecho del teclado, esto moverá los números del tablero hacia la dirección escogida y en el caso de que dos números iguales choquen, estos se suman. Cada movimiento que se ejecute de forma satisfacotia generará un nuevo número aleatorio en todo sentido, es decir, puede ser un 2 o un 4 y éste puede aparecer en cualquier parte del tablero.

### Tablero
El tablero se define desde el inicio como una matriz 4x4, aunque se debe de representar como un cuadrado con celdas que formen las diviciones cuadradas 4x4 de cada valor dentro de esa matriz.

### Movimiento
El movimiento es una de las cosas más tediosas, cada función de movimiento debía verificar según su dirección, cada posición de la matriz, es decir, si el número que le sigue hacia esa dirección definida es un 0, entonces el número se cambia de posición con ese 0, si los números eran iguales se sumaban y como último caso era el que el número fuese diferente y además no fuese 0, en ese caso no sucedía nada al menos en esa sección.

### Condición de ganador
Para definir si el jugador había logrado ganar, tan solo se necesitaba encontrar un 2048 en cualquier parte del tablero.

### Derrota y Condiciones de derrotas.
Hay dos formas de perder, una es que el tiempo se acabase, el cual se define como 5 minutos. La otra forma de perder es que el jugador no pudiese ejecutar movimientos hacia ninguna dirección, una función que evalúe si es posible moverse después de cada jugada hecha.
La derrota debía indicar la puntuación obtenida y permitir al jugador volver al inicio o salir del juego.

### Puntuación & Leaderboard (Login y Score)
Analizando el juego original pude determinar que la puntuación era distinta de la condición de ganador; es decir, la forma original de calcular el puntaje era mediante cada suma que se efectuava en los movimientos que el jugador hiciese, por lo que la puntuación podía obtener números mayores a 2048. Mi mejor puntuación jugándolo es mayor a los 4000, pero aún no he podido alcanzar un posición del tablero con el número 2048, eso fue lo primero que me hizo dudar de como se calculaba dicho valor.
El juego debe de mostrar al inicio un leaderboard, el cual tendrá el nombre que el jugador ingresó en la primera ventana y además la puntuación que consiguió al final, ya sea ganando o perdiendo.

### Traductor
El traductor debe de permitir al jugador escoger la base númerica en la que se quiere jugar, entre decimal, binario, octal y hexadecimal. El juego sigue funcionando en decimal siempre, pero al jugador se le muestra una matriz distinta que es la que está traducida a la base escogida.