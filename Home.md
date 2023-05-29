Welcome to the tw_E10X_2022_2023-panaderias_larry wiki!

El trabajo consiste inicialmente en usar unos datos iniciales de la ree sobre la generación de energía en España, aunque luego se poddrán añadir más datos, con esos datos, crearemos varias funciones de distintos tipos como cálculos matemáticos, visualozación de datos, ordenar y filtrar los datos  u otras funciones que ya no tengan que ver con los datos iniciales como cargar nuevos datos. Luego todo eso lo meteremos en un menú para que el usuario pueda trabajar a su gusto ocn la mayor cantidad de libertad posible.

Nosotros para este trabajo hemos usado varias funciones, algunas para permitir al usuario ver los datos reales y luego algunos cálculos estadísticos básicos como sumatorios, medias, porcentajes y maximo y minimo.

Los cálculos matemáticos son: sumatorio, medias, porcentajes y maximon y minimo
Luego hay otras funciones que permiten que acceden a otros ficheros que no estaban accesibles inicialmente que muestran otros datos de interes como precio, balance o  el uso de energías renovables y no renovables.
Y la función menú que crea el menú para que el usuario elija la opción a realizar

He usado 3 ficheros además del inicial, todos representan el intervalo 1/1/2021 - 31/12/2022, cada fila del ficheero tiene 24 datos, cada uno representando un mes. Para leerlos he usadoif else if ya que todos los datos van entre comillas y detrás de una coma, usando esta condición (c == ' " ' && d == ' , ') siendo c el último crácter escaneado y d el penúltimo. Como todos los csv que se descargan de la ree están ordenados igual, he usado ese código para todos.


Al usuario se le presentará un menú donde podrá elegir si quiere ver cálculos matemáticos, imprimir datos reales o cerrar el programa, )si elige los cálculos o los datos, se le darán más opciones para elegir y será un bucle en el que podrá elegir todas las subopciones que quiera hasta que elija la subopción de salir, esto ocurrirá para ambos los datos reales y los cálculos matemáticos, no hemos conseguido poder volver atrás una vez seleccionada la primera opción por lo que si elige datos reales, podrá ver todos los que quiera todas las veces que quiera pero ya no podrá ver cálculos estadísticos sin reiniciar el programa y viceversa.![](https://github.com/aigora/tw_E10X_2022_2023-panaderias_larry/blob/master/Imagenes/Dimension%20final/menuprincipal.png)![](https://github.com/aigora/tw_E10X_2022_2023-panaderias_larry/blob/master/Imagenes/Dimension%20final/manudatosreales.png)![](https://github.com/aigora/tw_E10X_2022_2023-panaderias_larry/blob/master/Imagenes/Dimension%20final/menucalculos.png)![](https://github.com/aigora/tw_E10X_2022_2023-panaderias_larry/blob/master/Imagenes/Dimension%20final/muestradelbulce.png)

