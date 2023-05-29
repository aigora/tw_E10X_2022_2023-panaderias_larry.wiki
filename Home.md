Welcome to the tw_E10X_2022_2023-panaderias_larry wiki!

El trabajo consiste inicialmente en usar unos datos iniciales de la ree sobre la generación de energía en España, aunque luego se poddrán añadir más datos, con esos datos, crearemos varias funciones de distintos tipos como cálculos matemáticos, visualozación de datos, ordenar y filtrar los datos  u otras funciones que ya no tengan que ver con los datos iniciales como cargar nuevos datos. Luego todo eso lo meteremos en un menú para que el usuario pueda trabajar a su gusto ocn la mayor cantidad de libertad posible.

Nosotros para este trabajo hemos usado varias funciones, algunas para permitir al usuario ver los datos reales y luego algunos cálculos estadísticos básicos como sumatorios, medias, porcentajes y maximo y minimo.

El sumatorio es un bucle que suma todos los mese de un tipo generacion, para hallar el total del año que luego nos será útil para otras funciones.
La medias consisten en dividir el total de generacion del año usando la última fila del archivo .csv y el sumatorio y dividir cada uno de los dos entre 12
Los porcentajes usan cada uno una formula según lo que representen usando sumatorios, totales de mes o totales de año.
Luego hay otras funciones quu permiten que acceden a otros ficheros que no estaban accesibles inicialmente que muestran otros datos de interes como precio, balance o  el uso de energías renovables y no renovables.
Y la función menú que crea el menú para que el usuario elija la opción a realizar

He usado 3 ficheros además del inicial, todos los ficheros representan el intervalo de tiempo 1/1/2021 al 31/12/2022, y están en intervalos mensuales, cada fila tiene 24 datos, cada uno representando un mes. Para leer los ficheros he usado un if else if ya que todos los datos van entre comillas y detrás de una coma entonces usando esta estructura puse la condición de (c == ' " ' && d == ' , ') siendo c el último crácter escaneado y d el penúltimo, y luego puse un else if para arreglar los datos que eran 0. Como todos los csv que se descargan de la ree están ordenados igual, he usado ese código para todos


Al usuario se le presentará un menú donde podrá elegir si quiere ver cálculos matemáticos, imprimir datos reales o cerrar el programa, si elige los cálculos o los datos, se le darán más opciones para elegir y será un bucle en el que podrá elegir todas las subopciones que quiera hasta que elija la subopción de salir, esto ocurrirá para ambos los datos reales y los cálculos matemáticos, no hemos conseguido poder volver atrás una vez seleccionada la primera opción por lo que si elige datos reales, podrá ver todos los que quiera todas las veces que quiera pero ya no podrá ver cálculos estadísticos sin reiniciar el programa y viceversa.

