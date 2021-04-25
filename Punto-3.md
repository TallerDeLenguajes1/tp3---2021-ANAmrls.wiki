# Punto 3

La diferencia entre la memoria estática y la memoria dinámica, es que la estática es el espacio de memoria que se crea al declarar variables dentro de una función (el tamaño de las variables debe ser conocido antes de la compilación); la memoria dinámica, en cambio, se reserva en tiempo de ejecución.

## Stack - Características

+ Se asigna en los llamados de funciones
+ La información se almacena en forma secuencial (estructura LIFO), por lo que es de acceso más rápido
+ El tamaño de las variables se debe conocer al compilar
+ La memoria se libera automáticamente, cuando la función se extingue

## Heap - Características

+ La asignación puede suceder en cualquier momento
+ La información es almacenada de manera aleatoria, por lo que es de acceso más lento
+ El tamaño de las variables puede ser desconocido
+ Es tarea del programador liberar la memoria utilizada

## Usos

La reserva de memoria dinámica se debe usar cuando no conocemos _a priori_ la cantidad o el tamaño de los datos a tratar (por ejemplo,  cuando queremos que el usuario ingrese algún valor). La memoria estática se usa siempre que conozcamos la cantidad de datos con los que trabajará el programa.