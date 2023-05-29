Hemos usado 3 estructuras para el programa: 

[ESTRUCTURAS] (https://github.com/aigora/tw_E10X_2022_2023-afg/blob/369c116adc96a4b53422e551712565fa15cb09f8/Estructuras%20usadas.c)

La primera estructura _fecha_ contiene variables para mes y año, variables que se repetían en el código, ya que el usuario tenía que introducir por teclado más de una vez un mes y un año para que el programa pudiese continuar.

_fecha_ está dentro de la estructura _variables_, estas variables se repetían en las 6 opciones que ofrecía el menú, por lo que meterlas en una estructura y no inicializar una variable nueva para cada caso era más inteligente. Esta estructura aparece en el _main_ y en la función _buscar_datos_.

Por último está el vector de estructuras _fichero_, dentro de esta estructura hay inicializado un solo vector de 24 elementos llamado _datos_. Teníamos inicializados 17 vectores de 24 elementos en el _main_ para cada una de las energías del fichero, era más fácil meterlos en un vector de estructuras de 17 elementos.