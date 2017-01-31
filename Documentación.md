# Información general

El programa está formado por tres clases distintas que representan todos los elementos del Carcassonne:

* [Partida](https://github.com/vbotas/PracticaFinal-ISI/wiki/Documentaci%C3%B3n#clase-partida)
* [Jugador](https://github.com/vbotas/PracticaFinal-ISI/wiki/Documentaci%C3%B3n#clase-jugador)
* [Pieza_terreno](https://github.com/vbotas/PracticaFinal-ISI/wiki/Documentaci%C3%B3n#clase-pieza_terreno)

Cada una de estas clases tienen una serie de métodos y atributos necesarios para "simular" una partida real, que se pueden ver a continuación.


# Clase "Partida"

Clase para representar una partida real.

## Atributos

### .turno

Tipo: _int_

Turno de la partida.

### .jugadores

Tipo: Array de [_Jugadores_](https://github.com/vbotas/PracticaFinal-ISI/wiki/Documentaci%C3%B3n#clase-jugador)

Corresponde a todos los jugadores de la partida.

### .baraja

Tipo: Array de [_Pieza\_terreno_](https://github.com/vbotas/PracticaFinal-ISI/wiki/Documentaci%C3%B3n#clase-pieza_terreno)

Almacena todas las piezas de terreno que aún se pueden jugar, es decir, todas aquellas que aún no se han añadido al tablero.

### .tablero

Tipo: Array de [_Pieza\_terreno_](https://github.com/vbotas/PracticaFinal-ISI/wiki/Documentaci%C3%B3n#clase-pieza_terreno)

Almacena todas las piezas de terreno que ya se han jugado.

### .caminos_encontrados

Tipo: Array de array de [_Pieza\_terreno_](https://github.com/vbotas/PracticaFinal-ISI/wiki/Documentaci%C3%B3n#clase-pieza_terreno)

Lista con todos los caminos que ya se han cerrado. Cada camino es una lista de elementos de la clase [Pieza_terreno](https://github.com/vbotas/PracticaFinal-ISI/wiki/Documentaci%C3%B3n#clase-pieza_terreno).

### .monasterios_encontrados

Tipo: Array de [_Pieza\_terreno_](https://github.com/vbotas/PracticaFinal-ISI/wiki/Documentaci%C3%B3n#clase-pieza_terreno)

Lista con todas las piezas de monasterio que ya se han cerrado.

### .lista_turnos

Tipo: Array de [_Jugadores_](https://github.com/vbotas/PracticaFinal-ISI/wiki/Documentaci%C3%B3n#clase-jugador)

Representa el jugador que debe jugar en cada turno de la partida.

## Métodos

### .num_jug_correcto(*self*, nombres_jugadores)

* Parámetros de entrada:
    * nombres_jugadores: *Array* de *string*

* Parámetros de salida: *bool*

* Descripción: Método que comprueba que el número de jugadores sea el correcto, comprobando que se encuentre entre 2 (número mínimo de jugadores) y 4 (número máximo de jugadores).

### .nombres_jug_correcto(*self*, nombres_jugadores)

* Parámetros de entrada:
    * nombres_jugadores: *Array* de *string*

* Parámetros de salida: *bool*

* Descripción: Método que comprueba que el nombre de los jugadores sea correcto, es decir, cuenta la frecuencia de repetición de los nombres, obligando a que sea como máximo 1.

### .inicializar_jugadores(*self*, nombres_jugadores)

* Parámetros de entrada:
    * nombres_jugadores: *Array* de *string*

* Parámetros de salida: *Array* de [_Jugadores_](https://github.com/vbotas/PracticaFinal-ISI/wiki/Documentaci%C3%B3n#clase-jugador)

* Descripción: Método para inicializar la lista de jugadores, introduciendo cada nombre de jugador en un array.

### .inicializar_baraja(*self*)

* Parámetros de salida: *Array* de [_Pieza\_terreno_](https://github.com/vbotas/PracticaFinal-ISI/wiki/Documentaci%C3%B3n#clase-pieza_terreno)

* Descripcion: Método para inicializar la baraja, indicándole los distintos tipos de pieza que existen, y metiendo en el array de la baraja los tipos de pieza * el número de piezas de cada tipo.

### .inicializar_tablero(*self*)

* Parámetros de salida: *Array* de [_Pieza\_terreno_](https://github.com/vbotas/PracticaFinal-ISI/wiki/Documentaci%C3%B3n#clase-pieza_terreno)

* Descripcion: Método para incializar el tablero, se incializa con una única pieza que será de tipo "10", y que se situará en las coordenadas [0,0].

### .asignar_turnos(*self*)

* Parámetros de salida: *Array* de [_Jugadores_](https://github.com/vbotas/PracticaFinal-ISI/wiki/Documentaci%C3%B3n#clase-jugadores)

* Descripcion: Crea un array de 72 posiciones correspondiente al jugador que le toca en cada turno.

### .inicializar(*self*, nombres_jugadores)

* Parámetros de entrada: 
    * nombres_jugadores: *Array* de *string*

* Descripcion: Método para inicializar todos los elementos de la partida, se llamará a todos los métodos anteriores para inicializar cada atributo.
	+ *turno*: Al iniciar la partida se iguala a "1".
	+ *jugadores*: Se llama al método `inicializar_jugadores`, quedando en la baraja las piezas que aún se pueden jugar.
	+ *baraja*: Llama al método `inicializar_baraja`, justo después se ejecutará `random.shuffle(self.baraja)` método importado de la librería "random", para aleatorizar la baraja.
	+ *tablero*: Llamará al método `inicializar_tablero`, donde se almacenarán las fichas que ya se han jugado.

### .jugador_turno(*self*)

* Parámetros de salida:
    * jugador: [_Jugador_](https://github.com/vbotas/PracticaFinal-ISI/wiki/Documentaci%C3%B3n#clase-jugador)

* Descripción: Devuelve el jugador al que le toca jugar en el turno actual.

### .orden_jugadores_ptos(*self*, lista_jugadores)

* Parámetros de entrada:
    * lista_jugadores: *Array* de [_Jugadores_](https://github.com/vbotas/PracticaFinal-ISI/wiki/Documentaci%C3%B3n#clase-jugador)

* Parámetros de salida:
    * lista_jugadores: *Array* de [_Jugadores_](https://github.com/vbotas/PracticaFinal-ISI/wiki/Documentaci%C3%B3n#clase-jugador)

* Descripción: Método para ordenar los jugadores en función de la puntuación de cada uno de ellos.

### .sacar_pieza(self)

* Parámetros de salida:
    * pieza_sacada: [_Pieza\_terreno_](https://github.com/vbotas/PracticaFinal-ISI/wiki/Documentaci%C3%B3n#clase-pieza_terreno)

* Descripción: Método para sacar una pieza de la baraja, el turno será igual a la longitud del tablero (ya que en cada turno se coloca una pieza), y cogeremos el elemento "turno-1" de la baraja, y haremos un "pop" del array de la baraja para que dicha pieza no vuelva a salir.

### .ver_pieza_tablero(*self*, coords)

* Parámetros de entrada:
    * coords: *Array* de *int*

* Parámetros de salida:
    * pieza: [_Pieza\_terreno_](https://github.com/vbotas/PracticaFinal-ISI/wiki/Documentaci%C3%B3n#clase-pieza_terreno)

* Descripción: Con este método vemos cuál es la pieza que está colocada en el tablero en unas coordenadas concretas. El método recorrerá el tablero hasta encontrar una pieza cuyas coordenadas coincidan con las coordenadas recibidas.

### .poner_pieza(*self*, pieza_colocar, coordenadas_colocar)

* Parámetros de entrada:
    * pieza_colocar: [_Pieza\_terreno_](https://github.com/vbotas/PracticaFinal-ISI/wiki/Documentaci%C3%B3n#clase-pieza_terreno)
    * coordenadas_colocar: *Array* de *int*

* Parámetros de salida:
    * *bool*

* Descripción: Método para comprobar si se puede colocar una pieza en la posición requerida o no, dentro de este método se llamará al método anterior para comprobar que las piezas que hay al lado de las coordenadas indicadas (si las hay) coinciden con el tipo de terreno en cada posición de la ficha. Si cumple los requisitos (comprobando los metodos de la condición), la pieza se añadirá al tablero, modificando antes las coordenadas de la pieza (ya que cuando se inicializa la pieza las coordenadas son "None"), y el jugador que será el jugador del turno.

### .se_puede_poner_norte(*self*, pieza_norte, pieza_colocar)

* Parámetros de entrada:
    * pieza_norte: [_Pieza\_terreno_](https://github.com/vbotas/PracticaFinal-ISI/wiki/Documentaci%C3%B3n#clase-pieza_terreno)
    * pieza_colocar: [_Pieza\_terreno_](https://github.com/vbotas/PracticaFinal-ISI/wiki/Documentaci%C3%B3n#clase-pieza_terreno)

* Parámetros de salida:
    * *bool*

* Descripción: Método llamado en el método anterior, para comprobar que la ficha que está al norte de la posición donde queremos colocar la pieza sacada de la baraja. Comprueba que la ficha que se encuentra al norte está vacía (no hay pieza) o que la posición inferior de la pieza sea igual a la posición superior de la pieza que queremos colocar.

### .se_puede_poner_sur(*self*, pieza_sur, pieza_colocar)

* Parámetros de entrada:
    * pieza_sur: [_Pieza\_terreno_](https://github.com/vbotas/PracticaFinal-ISI/wiki/Documentaci%C3%B3n#clase-pieza_terreno)
    * pieza_colocar: [_Pieza\_terreno_](https://github.com/vbotas/PracticaFinal-ISI/wiki/Documentaci%C3%B3n#clase-pieza_terreno)

* Parámetros de salida:
    * *bool*

* Descripción: Método llamado en el método `poner_pieza` para comprobar que la pieza que está al sur de la posición donde queremos colocar la pieza sacada de la baraja. Comprueba que la ficha que se encuentra al sur, está vacía (no hay pieza) o que la posición superior de la pieza sea igual a la posición inferior de la pieza que queremos colocar.

### se_puede_poner_este(*self*, pieza_este, pieza_colocar)

* Parámetros de entrada:
    * pieza_este: [_Pieza\_terreno_](https://github.com/vbotas/PracticaFinal-ISI/wiki/Documentaci%C3%B3n#clase-pieza_terreno)
    * pieza_colocar: [_Pieza\_terreno_](https://github.com/vbotas/PracticaFinal-ISI/wiki/Documentaci%C3%B3n#clase-pieza_terreno)

* Parámetros de salida:
    * *bool*

* Descripción: Método llamado en el método **poner_pieza** para comprobar que la pieza que está al este de la posición donde queremos colocar la pieza sacada de la baraja. Comprueba que la ficha que se encuentra al este está vacía (no hay pieza) o que la posición izquierda de la pieza sea igual a la posición derecha de la pieza que queremos colocar.

### .se_puede_poner_oeste(*self*, pieza_oeste, pieza_colocar)

* Parámetros de entrada:
    * pieza_oeste: [_Pieza\_terreno_](https://github.com/vbotas/PracticaFinal-ISI/wiki/Documentaci%C3%B3n#clase-pieza_terreno)
    * pieza_colocar: [_Pieza\_terreno_](https://github.com/vbotas/PracticaFinal-ISI/wiki/Documentaci%C3%B3n#clase-pieza_terreno)

* Parámetros de salida:
    * *bool*

* Descripción: Método llamado en el método **poner_pieza** para comprobar que la pieza que está al oeste de la posición donde queremos colocar la pieza sacada de la baraja. Comprueba que la ficha que se encuentra al oeste, está vacía (no hay pieza) o que la posición derecha de la pieza sea igual a la posición izquierda de la pieza que queremos colocar.

### .introducir_meeple(*self*, posicion_meeple)

* Parámetros de entrada:
    * posicion_meeple: *int*

* Parámetros de salida:
    * *bool*

* Descripcion: Método utilizado para colocar un meeple en la última ficha colocada en el tablero. En primer lugar, se comprueba que el jugador todavía tiene meeples disponibles, en caso afirmativo, se coloca el meeple en la posición indicada (de 0 a 8, siendo 0: Norte, 1: Noreste, 2: Este, 3: Sureste, 4: Sur, 5: Suroeste, 6: Oeste, 7: Noroeste, 8: Centro).

### .buscar_tipo_en_tablero(*self*, tipo)

* Parámetros de entrada:
    * tipo: *string*

* Parámetros de salida:
    * piezas:  *Array* de [_Pieza\_terreno_](https://github.com/vbotas/PracticaFinal-ISI/wiki/Documentaci%C3%B3n#clase-pieza_terreno)

* Descripcion: Método que busca las piezas que tiene un tipo determinado en alguno de sus lados y las almacena en un array.

### .comprobar_cierre_monasterio(*self*)

* Descripcion: Método que llama al método anterior, indicándole que busque piezas con el tipo "Monasterio".

### .buscar_ind_jugador(*self*, jugador)

* Parámetros de entrada:
    * jugador: *String*

* Parámetros de salida:
    * ind: *int*

* Descripción: Busca el índice en el array de jugadores en el que se encuentre el jugador requerido.

### .jugador_con_mas_meeples(*self*, piezas, tipo_terreno)

* Parámetros de entrada:
    * tipo_terreno: *String*
    * piezas: *Array* de [_Pieza\_terreno_](https://github.com/vbotas/PracticaFinal-ISI/wiki/Documentaci%C3%B3n#clase-pieza_terreno)

* Parámetros de salida:
    * jugadores: *Array* de [_Jugadores_](https://github.com/vbotas/PracticaFinal-ISI/wiki/Documentaci%C3%B3n#clase-jugador)

* Descripción: Método que devuelve el/los jugadores que más meeples tienen en una lista de piezas que se le pasa. Si hay más de un jugador con meeples en esa pieza, nos quedamos con el que mas tenga comprobando la frecuencia con la que aparecen los nombres.

### .buscar_caminos_cerrados(*self*, pieza)

* Parámetros de entrada:
    * pieza: [_Pieza\_terreno_](https://github.com/vbotas/PracticaFinal-ISI/wiki/Documentaci%C3%B3n#clase-pieza_terreno)

* Parámetros de salida:
    * caminos: *Array* de [_Pieza\_terreno_](https://github.com/vbotas/PracticaFinal-ISI/wiki/Documentaci%C3%B3n#clase-pieza_terreno)

* Descripcion: Busca si la pieza pasada participa en un camino ya cerrado, y se devuelven estos caminos con las piezas ordenadas por sus coordenadas.

### .sumar_puntos_monasterio(*self*,piezas_monasterio)

* Parámetros de entrada:
    * *piezas_monasterio*: *Array* de [_Pieza\_terreno_](https://github.com/vbotas/PracticaFinal-ISI/wiki/Documentaci%C3%B3n#clase-pieza_terreno)

* Descripcion: Suma los puntos en el caso de que se haya completado un monasterio que se pasa como argumento.

### .comprobar_cierre_camino(*self*)

* Descripcion: Comprueba si algún camino se ha cerrado y suma su puntuación al jugador con más meeples en él.

### .es_castillo(*self*,pieza)

* Parámetros de entrada:
    * pieza: [_Pieza\_terreno_](https://github.com/vbotas/PracticaFinal-ISI/wiki/Documentaci%C3%B3n#clase-pieza_terreno)

* Parámetros de salida:
    * castillo : Boolean
    * n_piezas:  *Longitud del Array* de [_Pieza\_terreno_](https://github.com/vbotas/PracticaFinal-ISI/wiki/Documentaci%C3%B3n#clase-pieza_terreno)

* Descripcion: Comprueba si algún castillo se ha cerrado.

### .buscar_castillos(*self*,pieza_inicio,pieza,piezas):

* Parámetros de entrada:
    * pieza_inicio: [_Pieza\_terreno_](https://github.com/vbotas/PracticaFinal-ISI/wiki/Documentaci%C3%B3n#clase-pieza_terreno)
    * pieza: [_Pieza\_terreno_](https://github.com/vbotas/PracticaFinal-ISI/wiki/Documentaci%C3%B3n#clase-pieza_terreno)
    * caminos: *Array* de [_Pieza\_terreno_](https://github.com/vbotas/PracticaFinal-ISI/wiki/Documentaci%C3%B3n#clase-pieza_terreno)

* Parámetros de salida:
    * pieza_inicio: [_Pieza\_terreno_](https://github.com/vbotas/PracticaFinal-ISI/wiki/Documentaci%C3%B3n#clase-pieza_terreno)
    * pieza: [_Pieza\_terreno_](https://github.com/vbotas/PracticaFinal-ISI/wiki/Documentaci%C3%B3n#clase-pieza_terreno)
    * piezas: *Array* de [_Pieza\_terreno_](https://github.com/vbotas/PracticaFinal-ISI/wiki/Documentaci%C3%B3n#clase-pieza_terreno)

* Descripcion: Método para buscar fichas con el terreno castillo consecutivas. LLama al método casos para hacer que sea recursivo.

### puntuacion_castillos(*self*,piezas,castillo):

* Parámetros de entrada:
    * castillo: Boolean
    * piezas: *Array* de [_Pieza\_terreno_](https://github.com/vbotas/PracticaFinal-ISI/wiki/Documentaci%C3%B3n#clase-pieza_terreno)

* Parámetros de salida:
    * untos: int

* Descripcion: Método actualizar la puntuacion en los jugadores que cierran un castillo.

### .comprobar_cierre_granjas(*self*)

* Descripcion: Busca el jugador o jugadores con mas meeples en granjas y les suma diez puntos.

### .comprobar_cierres(*self*)

* Descripción: Comprueba si se han cerrado caminos, monasterios o castillos.


#Clase "Jugador"

Clase para representar a cada jugador.

## Atributos

### .nombre

Tipo: _string_

Nombre del jugador. 

### .meeples

Tipo: _int_

Número de meeples que puede utilizar el jugador. 


### .puntuacion

Tipo: _int_

Número de puntos que ha obtenido el jugador. 


## Métodos

### .\_\_init\_\_(*self*, nombre)

* Parámetros de entrada: 
   * nombre: _string_. Nombre que se le desea asignar al jugador.

* Descripción: Método para inicializar la clase *Jugador*. A cada atributo se le asigna el valor:
    * nombre: Nombre pasado como argumento.
    * meeples: 8.
    * puntuacion: 0.

### .actualizar_puntuacion(*self*, puntos)

* Parámetros de entrada: 
   * puntos: _int_. Número de puntos que se le desea añadir al jugador.

* Descripción: Método que recibe un número de puntos y se suman al atributo *puntuación*.


# Clase "Pieza_terreno"

Clase para representar cada pieza de terreno que hay en el juego.

## Atributos

### .tipo

Tipo: _int_

Tipo de la pieza. Cada tipo se diferencia del resto por los terrenos que lo forman. Tan sólo se da soporte a los tipos de pieza que van del 1 al 19.

### .posicion

Tipo: Array de _string_.

Distribución de los terrenos en la pieza. Es una lista que almacena el tipo de terreno de las ocho divisiones de la pieza y del centro.

La distribución de la lista es:

``` python
["Norte", "Noreste", "Este", "Sureste", "Sur", "Suroeste", "Oeste", "Noroeste", "Centro"]
```

### .coordenadas

Tipo: Array de _int_

Ubicación de la pieza en el tablero. Es una lista de la forma:

``` python
[CoordenadaX, CoordenadaY]
```

### .meeples

Tipo: _int_

Posición del meeple ubicado en la pieza. A continuación se incluyen los valores que puede tomar y la posición a la que correspondería de la pieza:

* None: Ningún meeple colocado en la ficha.
* 0: Norte
* 1: Noreste
* 2: Este
* 3: Sureste
* 4: Sur
* 5: Suroeste
* 6: Oeste
* 7: Noroeste
* 8: Centro

### .jugador

Tipo: [_Jugador_](https://github.com/vbotas/PracticaFinal-ISI/wiki/Documentaci%C3%B3n#clase-jugador)

Jugador que ha colocado la pieza.


## Métodos

### .\_\_init\_\_(*self*, tipo)

* Parámetros de entrada:
    * tipo: *int*. Tipo de la pieza.

* Descripción: Inicialización de un elemento de _Pieza\_terreno_. Los atributos toman los valores:
	+ tipo: Tipo recibido como argumento
	+ posición: Llama al método `asignar_posicion` pasándole el tipo
	+ coordenadas: [None,None].
	+ meeples: None
	+ jugador: None

### .posicion_tipo_terreno_en_pieza(*self*, tipo_terreno)

* Parámetros de entrada:
    * tipo_terreno: *string*.

* Parámetros de salida:
    * indices_posicion: *Array* de *int*.

* Descripción: Método que devuelve los índices de posición en los que coincide el tipo de terreno que se le pasa como argumento.

### .repetir_pieza(*self*)

* Parámetros de salida: 
    * pieza_repetida: *Array* de elementos de *Pieza_terreno*

* Descripción: Método que repite cada pieza, el número de veces que aparezca en el juego real. Esta función es la que se llama para inicializar la baraja y que se introduzcan las 72 piezas totales de los 19 tipos que existen.

### .asignar_posicion(*self*, tipo)

* Parámetros de entrada:
    * tipo: *int*

* Parámetros de salida:
    * posicion: *Array* de *string*

* Descripción: Método que asigna los distintos tipos de territorios al atributo *posición*.

