En esta página se describe el procedimiento en el que se deberían ejecutar los distintos métodos en una hipotética interfaz. Este procedimiento tiene tres pasos generales:

1. Inicialización de la partida.
2. Desarrollo del juego.
3. Finalización de la partida.


## 1. Inicialización de la partida

Para inicializar la partida bastará con utilizar el método `inicializar` de la clase `Partida`, pasándole únicamente como argumento una lista con los nombres de los jugadores. Tan sólo permite entre 2 y 4 jugadores, y un nombre no se puede repetir para varios jugadores. Devuelve una estructura de la clase `Partida`. Más información de este método [aquí](https://github.com/vbotas/PracticaFinal-ISI/wiki/Documentaci%C3%B3n#inicializarself-nombres_jugadores).

Un ejemplo de ejecución sería:

``` python
lista_nombres = ['Paco','Ana','Laura','Pepe']
partida = Partida().inicializar(lista_nombres)
```

***

## 2. Desarrollo del juego

Cada turno se ha supuesto que se divide en cinco etapas:

1. Obtención del jugador que jugará el turno.
2. Extracción de la pieza de terreno de la baraja.
3. Colocación de la pieza por parte del jugador en el tablero.
4. Introducción de un *meeple* del jugador en la pieza, si es necesario.
5. Comprobación del cierre de caminos, castillos y monasterios.

### 2.1. Obtención del jugador que jugará el turno

Se realizará utilizando el método `jugador_turno` de la clase `Partida`. No toma ningún argumento. Devuelve una estructura de la clase `Jugador` correspondiente al jugador de ese turno. Más información de este método [aquí](https://github.com/vbotas/PracticaFinal-ISI/wiki/Documentaci%C3%B3n#jugador_turnoself).

Ejemplo de uso:

``` python
jugador = partida.jugador_turno()
```

### 2.2. Extracción de la pieza de terreno de la baraja

Se hace por medio del método `sacar_pieza` de la clase `Partida`. No toma ningún argumento. Devuelve una estructura de la clase `Pieza_terreno` correspondiente a la pieza que se jugará en ese turno. Más información de este método [aquí](https://github.com/vbotas/PracticaFinal-ISI/wiki/Documentaci%C3%B3n#sacar_piezaself).

Ejemplo de uso:

``` python
pieza_sacada = partida.sacar_pieza()
```

### 2.3. Colocación de la pieza por parte del jugador en el tablero

Hay que utilizar el método `poner_pieza` de la clase `Partida`. Es necesario pasarle como argumento la estructura de la pieza que se pretende colocar y las coordenadas en las que se ubicaría. Devuelve un *booleano* que indica si se ha colocado o no, dependiendo de las piezas que hay alrededor de esas coordenadas. Más información de este método [aquí](https://github.com/vbotas/PracticaFinal-ISI/wiki/Documentaci%C3%B3n#poner_piezaself-pieza_colocar-coordenadas_colocar).

Ejemplo de uso:

``` python
pieza_a_colocar = pieza_sacada  # pieza_sacada es la obtenida en el paso anterior
coordenadas = [3, 2] # [Coordenada X, Coordenada Y]
success = partida.poner_pieza(pieza_a_colocar,coordenadas)
```

### 2.4. Introducción de un *meeple* del jugador en la pieza

Este método solo se llamaría si el jugador desea colocar un meeple en la pieza que acaba de colocar. Se utiliza el método `introducir_meeple` de la clase `Partida`. Recibe como argumento un entero correspondiente a la posición de la pieza en la que se quiere introducir el meeple (se puede consultar [aquí](https://github.com/vbotas/PracticaFinal-ISI/wiki/Criterios-de-dise%C3%B1o#m%C3%A9todos)). Devuelve un booleano que indica si se ha introducido o no. Más información de este método [aquí](https://github.com/vbotas/PracticaFinal-ISI/wiki/Documentaci%C3%B3n#introducir_meepleself-posicion_meeple)

Ejemplo de uso:

``` python
posicion_meeple = 3  # sureste
success = partida.introducir_meeple(posicion_meeple)
```

### 2.5. Comprobación del cierre de caminos, castillos y monasterios

Para finalizar el turno, se comprueba si se han cerrado nuevos caminos, castillos o monasterios. Se llama al método `comprobar_cierres` de la clase `Partida`, que no recibe ningún argumento ni devuelve ningún valor, sino que actualiza la puntuación de los jugadores y registran los caminos, castillos y/o monasterios que se han completado. Más información de este método [aquí](https://github.com/vbotas/PracticaFinal-ISI/wiki/Documentaci%C3%B3n#comprobar_cierresself)

Uso:

``` python
partida.comprobar_cierres()
```
***

## 3. Finalización de la partida

Para la finalización se la partida se considera que hay dos pasos:

1. Sumar la puntuación de las granjas.
2. Obtener la clasificación final.

### 3.1. Sumar la puntuación de las granjas

Se utiliza el método `comprobar_cierre_granjas` de la clase `Partida`. Al igual que `comprobar_cierres`, no recibe ni devuelve argumentos, sino que actualiza la puntuación de los jugadores. 

Uso:

``` python
partida.comprobar_cierre_granjas()
```

### 3.2. Obtener la clasificación final

Se usa el método `orden_jugadores_ptos` de la clase `Partida`. Recibe como argumento una lista de estructuras de la clase `Jugador`, y la devuelve ordenada por su puntuación en sentido descendente. Más información de este método [aquí](https://github.com/vbotas/PracticaFinal-ISI/wiki/Documentaci%C3%B3n#orden_jugadores_ptosself-lista_jugadores)

Ejemplo de uso:

``` python
lista_jugadores = partida.jugadores[:-1]
partida.orden_jugadores_ptos(lista_jugadores)
```