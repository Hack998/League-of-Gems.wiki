# Descripción del proyecto

### El proyecto consiste en realizar un videojuego de tipo Online Battle Arena, donde el usuario pueda controlar un grupo de soldados que deberán superar obstáculos y vencer un grupo de enemigos que defenderán una gema que te permite pasar al siguiente nivel.

## El juego contiene los siguientes componentes:

## Tablero:
 El juego tendrá 6 pantallas distintas con 1 gema cada una y la pantalla final que tiene la gema ganadora: [INICIO] - [PRIM] - [KRUSKAL] - [DIJKSTRA] - [PATHFINDING]* que deberán ser diseñadas de forma que los soldados no puedan caminar en línea recta de lado a lado ni de arriba a abajo, es decir usted debe crear los obstáculos (arbustos, bloques, árboles, etc) y deben ser distintas entre sí, por lo que debe diseñar tableros funcionales. Un tablero funcional tendrá una base de salida para sus soldados, y tendrá una base de enemigos que estarán protegiendo la gema en cada pantalla. Adapte los tableros, al algoritmo que se debe usar en cada uno, ya que hay un caso de Pathfinding.

## Soldados y movimiento:
Utilice un equipo de 15 soldados de 80 pixeles de alto que iniciarán la partida al extremo izquierdo de la pantalla en su base de resguardo. Cada uno debe tener su propio comportamiento, ocupará su propio espacio en el tablero y tendrá su propia respuesta al algoritmo de búsqueda del camino más corto hacia el destino seleccionado por el jugador, justo como el sistema utilizado en LOL para mover jugadores. Investigue de qué forma programar este tipo de control de jugadores. Los Soldados podrán atacar a discreción según el modelo Online Battle Arena, utilizando poderes que el usuario seleccionará estratégicamente.

## Enemigos:
Los enemigos deberán ser mayoría, usted puede decidir el nivel del juego al inicio de la campaña escogiendo entre Fácil - 5 enemigos de más, Medio - 10 enemigos de más, Difícil - 20 enemigos de más. Los enemigos no deben caminar, únicamente estarán protegiendo la gema de forma estratégica y podrán atacar vertical y horizontalmente dependiendo de dónde se encuentre el soldado que lo ataca. Cada enemigo debe tener una barra de stamina encima que se debilitará con cada golpe recibido. Detrás de los enemigos se trabajará con un algoritmo genético guiado por la forma en que los enemigos ataquen, usted estará encargado con su grupo de trabajo de diseñar rasgos en la primera generación de enemigos que ante la función de aptitud, genere organismos óptimos que se recombinarán y darán origen a una nueva cepa de enemigos con mayor fuerza.

##  Barra de Ataques
El juego tendrá una barra de ataques en la parte inferior y el jugador tendrá la posibilidad de arrancar con 2 ataques desbloqueados, cada vez que el jugador logra superar una pantalla, se desbloquearán 2 ataques más y así sucesivamente hasta que en el último nivel se puedan utilizar todos los tipos de ataque. Recuerde que debe diseñar un sistema de ataques que le permita al juego tener fluidez según el nivel de dificultad seleccionado. Cada soldado debe tener una barra de stamina encima que se debilitará con cada golpe recibido. Si un soldado muere, se regenerará en la siguiente pantalla, esto permitirá que haya posibilidad de ir superando los enemigos que serán más fuertes.

## Log de movimientos
El juego deberá tener una pantalla en la esquina inferior derecha donde se imprimirá, qué algoritmo se está usando en esa pantalla, y se detallarán todos los movimientos que hace cada soldado cuando el usuario selecciona un punto al cual deben llegar y mostrará la leyenda “Soldados reunidos” una vez que todos estén ubicados en el punto. Si los soldados logran divisar enemigos deberá salir en la pantalla “Enemigo se aproxima”, para lo cual debe diseñar un sistema que detecte que más adelante hay enemigo.
