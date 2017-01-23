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

Clase para representar una partida real, los métodos diseñados son:
- ___num_jug_correcto___: Método que comprueba que el número de jugadores sea el correcto, comprobando que se encuentre entre 2 (número mínimo de jugadores) y 4 (número máximo de jugadores).
- ___nombres_jug_correcto___: Método que comprueba que el nombre de los jugadores sea correcto, es decir, cuenta la frecuencia de repetición de los nombres, obligando a que sea como máximo 1.
- ___inicializar_jugadores___: Método para inicializar la lista de jugadores, introduciendo cada nombre de jugador en un array.
- ___inicializar_baraja___: Método para inicializar la baraja, indicándole los distintos tipos de pieza que existen, y metiendo en el array de la baraja los tipos de pieza * el número de piezas de cada tipo.
- ___inicializar_tablero___: Método para incializar el tablero, se incializa con una única pieza que será de tipo "10", y que se situará en las coordenadas [0,0].
- ___inicializar___: Método para inicializar todos los elementos de la partida, se llamará a todos los métodos anteriores para inicializar cada atributo.
	+ *turno*: Al iniciar la partida se iguala a "1".
	+ *jugadores*: Se llama al método **inicializar_jugadores**, quedando en la baraja las piezas que aún se pueden jugar.
	+ *baraja*: Llama al método **inicializar_baraja**, justo después se ejecutará `random.shuffle(self.baraja)` método importado de la librería "random", para aleatorizar la baraja.
	+ *tablero*: Llamará al método **inicializar_tablero**, donde se almacenarán las fichas que ya se han jugado.
- ___orden_jugadores_ptos___: Método para ordenar los jugadores en función de la puntuación de cada uno de ellos.
- ___sacar_pieza___: Método para sacar una pieza de la baraja, el turno será igual a la longitud del tablero (ya que en cada turno se coloca una pieza), y cogeremos el elemento "turno-1" de la baraja, y haremos un "pop" del array de la baraja para que dicha pieza no vuelva a salir.
- ___ver_pieza_tablero___: Con este método vemos cuál es la pieza que está colocada en el tablero en unas coordenadas concretas. El método recorrerá el tablero hasta encontrar una pieza cuyas coordenadas coincidan con las coordenadas recibidas.
- ___poner_pieza___: Método para comprobar si se puede colocar una pieza en la posición requerida o no, dentro de este método se llamará al método anterior para comprobar que las piezas que hay al lado de las coordenadas indicadas (si las hay) coinciden con el tipo de terreno en cada posición de la ficha. Si cumple los requisitos (comprobando los metodos de la condición), la pieza se añadirá al tablero, modificando antes las coordenadas de la pieza (ya que cuando se iniciliza la pieza las coordenadas son "None"), y el jugador que será el jugador del turno.
- ___se_puede_poner_norte___: Método llamado en el método anterior, para comprobar que la ficha que está al norte de la posición donde queremos colocar la pieza sacada de la baraja. Comprueba que la ficha que se encuentra al norte está vacía (no hay pieza) o que la posición inferior de la pieza sea igual a la posición superior de la pieza que queremos colocar.
- ___se_puede_poner_este___: Método llamado en el método **poner_pieza** para comprobar que la pieza que está al este de la posición donde queremos colocar la pieza sacada de la baraja. Comprueba que la ficha que se encuentra al este está vacía (no hay pieza) o que la posición izquierda de la pieza sea igual a la posición derecha de la pieza que queremos colocar.
- ___se_puede_poner_sur___: Método llamado en el método **poner_pieza** para comprobar que la pieza que está al sur de la posición donde queremos colocar la pieza sacada de la baraja. Comrpueba que la ficha que se encuentra al sur, está vacía (no hay pieza) o que la posición superior de la pieza sea igual a la posición inferior de la pieza que queremos colocar.
- ___se_puede_poner_oeste___: Método llamado en el método **poner_pieza** para comprobar que la pieza que está al oeste de la posición donde queremos colocar la pieza sacada de la baraja. Comprueba que la ficha que se encuentra al oeste, está vacía (no hay pieza) o que la posición derecha de la pieza sea igual a la posición izquierda de la pieza que queremos colocar.
- ___introducir_meeple___: Método utilizado para colocar un meeple en la última ficha colocada en el tablero. En primer lugar, se comprueba que el jugador todavía tiene meeples disponibles, en caso afirmativo, se coloca el meeple en la posición indicada (de 0 a 8, siendo 0: Norte, 1: Noreste, 2: Este, 3: Sureste, 4: Sur, 5: Suroeste, 6: Oeste, 7: Noroeste, 8: Centro).
- ___buscar_tipo_en_tablero___: Método que busca las piezas que tiene un tipo determinado en alguno de sus lados y las almacena en un array.
- ___comprobar_cierre_monasterio___: Método que llama al método anterior, indicándole que busque piezas con el tipo "Monasterio".
- ___buscar_ind_jugador___: Busca el índice en el array de jugadores en el que se encuentre el jugador requerido.
- ___jugador_con_mas_meeples___: Método que devuelve el/los jugadores que más meeples tienen en una lista de piezas que se le pasa. Si hay más de un jugador con meeples en esa pieza, nos quedamos con el que mas tenga comprobando la frecuencia con la que aparecen los nombres.
- ___buscar_caminos_cerrados___:
- ___comprobar_cierre_camino___:


###Clase "Jugador"

Clase para representar a cada jugador, con los siguientes métodos:
- ___Método "init"___: Método para inicializar la clase **"Jugador"**, con los atributos **nombre**,**meeples**,**puntuacion**.
- ___actualizar_puntuacion___: Método que recibe un número de puntos y se suman al atributo **puntuación**.

####Clase "Pieza_terreno"

Clase para representar cada pieza de terreno que hay en el juego, los métodos creados son los siguientes:
- ___posicion_tipo_terreno_en_pieza___: Método que devuelve los índices de posición en los que coincide el tipo de terreno que se le pasa como argumento.
- ___repetir_pieza___: Método que repite cada pieza, el número de veces que aparezca en el juego real. Esta función es la que se llama para incializar la baraja y que se introduzcan las 72 piezas totales de los 19 tipos que existen.
- ___asignar_posicion___: Método que asigna los distintos tipos de territorios al atributo **posición**. El array se corresponde con la parte [Norte, Noreste, Este, Sureste, Sur, Suroeste, Oeste, Noroeste, Centro].
- ___Método "init"___: Método para incializar la clase **"Pieza_terreno"** con los atributos:
	+ *tipo*
	+ *posición*: Llama al método **asignar_posicion** pasándole un tipo de pieza.
	+ *coordenadas*: Inicialmente [None,None].
	+ *meeples*: Si no hay meeples colocados en la pieza, será "None", en caso de haberlos, será igual a la posición en la que se encuentran los meeples de [0,8].
	+ *jugador*: Jugador que ha colocado la pieza.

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