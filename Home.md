![Logo Carcassonne](http://gamefindr.co/wp-content/uploads/2015/03/LOGO-CARCASSONNE-1280x420.jpg "Logo Carcassonne")

***
# CRITERIOS DE DISEÑO

El programa está formado por 3 clases distintas:
	- Partida
	- Jugador
	- Pieza_terreno
que representan todos los elementos del Carcassonne.
Cada una de ewtas clases tienen una serie de métodos y atributos necesarios para "simular" una partida real, que se verán a continuación:

####Clase "Partida"
Clase para reprentar una partida real, los métodos diseñados son:
- ___num_jug_correcto___: Método que comprueba que el número de jugadores sea el correcto, comprobando que se encuentre entre 2 (número mínimo de jugadores) y 4 (número máximo de jugadores).
- ___nombres_jug_correcto___: Método que comprueba que el nombre de los jugadores sea correcto, es decir, cuenta la frecuencia de repetición de los nombres, obligando a que sea como máximo 1.
- ___inicializar_jugadores___: Método para inicializar la lista de jugadores, introduciendo cada nombre de jugador en un array.
- ___inicializar_baraja___: Método para inicializar la baraja, indicándole los distintos tipos de pieza que existen, y metiendo en el array de la baraja los tipos de pieza * el número de piezas de cada tipo.
- ___inicializar_tablero___: Método para incializar el tablero, se incializa con una única pieza que será de tipo "10", y que se situará en las coordenadas [0,0].
- ___inicializar___: Método para inicializar todos los elementos de la partida, se llamará a todos los métodos anteriores para inicializar cada atributo.
	+ *turno*: Al iniciar la partida se iguala a "1".
	+ *jugadores*: Se llama al método **inicializar_jugadores**, quedando en la baraja las piezas que aún se pueden jugar.
	+ *baraja*: Llama al método **inicializar_baraja**, justo después se ejecutará el siguiente método importado de la librería "random", para aleatorizar la baraja:
		:::python
		random.shuffle(self.baraja)

***
# REGLAS CARCASSONNE

Estas reglas se han extraído de la edición básica del juego, y se pueden consultar en [este enlace](https://carcassonneblog.files.wordpress.com/2015/03/carcassonne.pdf "Manual de juego").

## Elementos del juego

La edición básica del juego contiene:
* 72 piezas de territorio.
* 1 marcador de puntuación.
* 8 *meeples* por jugador. Se conoce por *meeple* a los seguidores o fichas de cada equipo.

## Desarrollo del juego
	
El objetivo del juego es conseguir la mayor puntuación posible. Para conseguir puntos se tiene que construir castillos y caminos y controlar campos y monasterios. Cada opción te da un número de puntos diferente y cada una tiene sus ventajas y sus inconvenientes.

El juego se desarrolla en turnos. En cada turno, un jugador debe colocar una pieza del terreno de manera que todos los segmentos de caminos, castillos y prados coincidan con las otras piezas. Es obligatorio que un lado de la pieza coincida al menos con un lado de otra pieza colocada (no se puede colocar una pieza que no toque con ninguna otra o que se toque sólo en una esquina, debe coincidir como mínimo un lado de la pieza). En el caso de que una pieza no se pueda ubicar en ningún punto, ésta será descartada.

Una vez colocada la pieza, el mismo jugador puede colocar uno de sus seguidores en una parte de la pieza que acaba de colocar. Existen cuatro tipos de terreno en los que se puede desplegar un seguidor:
* Un monasterio (un monje).
* Un castillo (un caballero).
* Un camino (un ladrón).
* Una granja (un campesino).

Sólo se puede colocar siempre que no haya ningún seguidor en el mismo castillo, granja o camino. Si ya existe un seguidor en esa zona (aunque no sea propio) no se podrá colocar ahí y se tendrá que buscar otra alternativa (o no poner ninguno).

Un seguidor no puede ser movido de sitio, pero sí puede ser recuperado. Para conseguir puntos de manera inmediata y recuperar seguidores, se tienen que cerrar castillos y caminos, y rodear monasterios. Las granjas no permiten recuperar seguidores y solo dan puntos al final de la partida.

Cada uno de los elementos proporcionan puntos en los siguientes casos:

* Castillo: Cuando está totalmente rodeada por una muralla y no quede ningún hueco abierto. Si hay más de un caballero, los puntos los obtiene el jugador que más caballeros haya colocado. En caso de empate, los dos (o los que sean) reciben la totalidad de los puntos.
* Camino: Cuando los segmentos de camino están conectados en ambos extremos con un segmento de ciudad, cruce o un monasterio. En el caso de que haya más de un ladrón se aplican las mismas reglas que en el castillo.
* Claustro: Cuando la pieza de territorio está completamente rodeada por otras piezas de territorio.
* Granja: Al final de la partida, el jugador con más seguidores en un prado (una zona cerrada que no se comunica con otras zonas) se lleva los puntos.

En cada caso se obtiene la siguiente puntuación:

* Castillo: 2 puntos por cada pieza de castillo y un punto adicional por cada escudo dentro del castillo.
* Camino: 1 punto por cada pieza del camino.
* Monasterio: 9 puntos y recuperamos al seguidor.
* Granjas: 3 puntos por cada castillo cerrado que linde con el prado.

Al final de la partida puede ocurrir que haya seguidores en caminos, castillos y monasterios inacabados. En cada caso, se anota 1 punto por pieza de castillo, camino o monasterio incompleto en el que se encuentre un seguidor.