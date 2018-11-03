# Problemas encontrados:

* Saber si el click que se hace esta un Sprite; Al haber varios Sprite en pantalla y cada uno tiene su propia lógica, se necesitaba saber en cual Sprite se estaba haciendo el click. Solución: mediante el método “getGlobalBounds” que posee la clase Sprite se pudieron obtener las dimensiones del Sprite y después se comparó con la posición del click de mouse.

* Intentar retornar o recibir arrays en métodos; Algunos de los métodos que se crearon necesitaban devolver o recibir arrays, el problema comenzó cuando el puntero que se enviaba tenía la información diferente a la esperada. Solución: En los métodos que necesitaban recibir un array se el paso el nombre del array (Ej: int array [5], lo que se envió es array), al hacer esto se logró que la información llegara completa. En los métodos que necesitaban retornar un array, se logró de forma sencilla para no perder la información, se hizo un puntero que apuntara al nombre del array (Ej; int *temp = array, y lo que se retorna es temp).

* Adaptar algoritmos de árboles a matrices; Los algoritmos de Prim y Kruskal, los cuales se encargan de crear un árbol de expansión mínima, fueron los que más problemas dieron en su implementación. Solución: Crear matrices que guarden la información de la lógica de los algoritmos y sobre esta información buscar la ruta más corta o la de menos peso.

* Capturar el click y/o la posición del ratón no es preciso. Cuando se desea capturar la posición del mouse en la ventana al utilizar la función getGlobalBounds().contains() resulta no ser preciso y captura la posición un tanto desviada. Con el fin de validar esto, se implementa condiciones para limitar la posición a la que se desea.

* Colorear los cuadros de ataques. Cuando se colorean los cuadros de ataque, luego resulta complicado eliminar ese color, por lo tanto se decida crear un arreglo con los distintos sprite en orden según sea el ataque. Pero se guardan sus referencias en el arreglo, de esta forma se asegura que se modifica el sprite de forma correcta.

* Información perdida dentro de un retorno. Cuando se realiza el retorno de un puntero se pierde o modifica la información dentro de la referencia, encontrado datos totalmente incongruentes con respecto a lo que se esperaba encontrar. Por ende, se decide eliminar este retorno y pasar la información como parámetro por referencia, así se modifica los datos sin sufrir perdida de datos.

* Movimientos suceden muy rápido. A la hora de ejecutar las acciones los sprites se mueven muy rápido, por lo cual no se logra apreciar que acción están realizando. De momento, este problema no se le ha encontrado solución, a pesar de intentar la utilización de la función sleep provista por SFML.




