![Primera ventana y bibliotecas](https://github.com/luisale06/OperationMoon2_LuisBarreda_KevinChac-n/blob/main/img_wiki/1.png)
![Instrucciones](https://github.com/luisale06/OperationMoon2_LuisBarreda_KevinChac-n/blob/main/img_wiki/2.png)
Para este primera imagen vemos las bibliotecas que se utilizaron en el código, asi como la ventana de about que basicamente es donde esta la información de los creadores y del proyecto esta cuenta con sus respectivas funciones, asi como sus labels. También cuenta con el botón para devolverse a la pantalla principal.
Para la segunda imagen vemos la ventana de instrucciones que viene siendo parecido a la primer ventana sin embargo esta enfocada a las instrucciones del juego.

![Funcion para crear los tops ](https://github.com/luisale06/OperationMoon2_LuisBarreda_KevinChac-n/blob/main/img_wiki/3.png)
![funcion para crear los tops 2](https://github.com/luisale06/OperationMoon2_LuisBarreda_KevinChac-n/blob/main/img_wiki/4.png)

Para estas imágenes vemos lo que es la función de Top, en la cual lo primero que se realiza  es la lectura del documento o archivo de texto. Posteriormente, se arman dos listas aparte, una de estas con los nombres de los jugadores y la otra con sus respectivos puntajes, seguidamente se evalúa que el puntaje actual sea mayor a alguno de la lista y si esta condición se cumple, se añade a la lista de puntajes (quedando de 8 y no de 7 puntajes). A esta nueva lista se le realiza el algoritmo Quick Sort y al finalizar, se elimina el último de esta. Quedando el puntaje actual ordenado respecto a los otros 6. Se obtiene el índice de este puntaje para añadir el nombre del jugador en la lista de nombres, justo en la posición en la que está el puntaje en la lista de puntajes y se elimina el último nombre también. Finalmente se añade la información necesaria para que el archivo de texto no cambie su disposición y finalmente se añade al archivo ".txt".



![Funcion Thread y timer](https://github.com/luisale06/OperationMoon2_LuisBarreda_KevinChac-n/blob/main/img_wiki/5.png)
Para esta imagen vemos lo que es la funcion encargada de los threads, asi como la funcion timer, la cual se encarga de crear el contador de tiempo, mediante diferentes comandos entre ellos esta el time.sleep(), a su vez cuenta con algunos otros comandos uno de ellos hace que se cierre la pantalla principal en caso de que el conatdor llegue a 60, asi como decir que es has ganado mediante el messagebox. 

![Movimiento de proyectiles](https://github.com/luisale06/OperationMoon2_LuisBarreda_KevinChac-n/blob/main/img_wiki/6.png)
![Movimiento de proyectiles](https://github.com/luisale06/OperationMoon2_LuisBarreda_KevinChac-n/blob/main/img_wiki/7.png)
Para esta otra imagen es la función encargada del movimiento de los proyectiles o bien ovnis en nuestro caso, la cual funciona mediante el estatuto While cuya función era que la función se implementara de manera infinita hasta su break (que el jugador pierda sería el caso), seguidamente mediante ciertos comandos, entre ellos el ".coords" y ".move", se logran mover para lugares aleatorios cada uno por separado, posterior a esto mediante el uso de la biblioteca random se logra generar números aleatorios cuya función es asignarse para que las direcciones y velocidad de cada proyectil sea diferente y varíe dependiendo de este mismo. Para finalizar mediante el uso de pygame se pudieron agregar los sonidos correspondientes.

![Movimiento del usuario](https://github.com/luisale06/OperationMoon2_LuisBarreda_KevinChac-n/blob/main/img_wiki/8.png)
Para esta imagen contamos con la función que hace posible el movimiento del vehículo usuario, el cual se logró mover mediante la implementación del comando “.move” lo que hace es mover al usuario la cantidad asignada a “x” y a “y”,  ahora mediante el comando “.bind” se logró hacer funcionar las teclas del teclado las flechas en este caso. 

![pantalla principal](https://github.com/luisale06/OperationMoon2_LuisBarreda_KevinChac-n/blob/main/img_wiki/9.png)
Para esta imagen vemos la pantalla principal, donde se encuentran la imágenes cargadas, los botones de esta misma, labels, entrada y las variables que se utilizan en todo el código
