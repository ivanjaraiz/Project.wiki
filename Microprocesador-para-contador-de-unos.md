* Sería posible realizar cualquier sistemas digital complejo utilizando exclusivamente un máquina de estados. 

      * Por ejemplo: Multiplicación binaria. 

      * Problema: La complejidad de la máquina  de estados depende exponecialmente del tamaño de datos.

* Solución: separamos el manejo de los datos de la ejecución del algoritmo. 

      * Tendremos unidades, con un ancho apropiado a los datos, realizando operaciones aritméticos/lógicas, almacenando 
      valores. 

      * Tendremos una unidad de control que dependerá del algoritmo a ejecutar, no de los datos. 

* Separamos nuestro sistema en: 
     * Ruta de datos (datapath).
     * Ruta de control (que le dice al datapath lo que tiene que hacer). 
***
Las rutas de datos (datapaths) se utilizan en las implementaciones de procesadores para realizar cálculos complejos y manipular datos.  

Una ruta de datos consta de elementos combinacionales (desplazadores, multiplexores, ALU ) y secuenciales (registros). 

Disponen de varias entradas de control que permiten escoger el modo  de funcionamiento de los distintos  componentes internos. 

También  pueden tener  salidas de control para señalizar sucesos o resultados parciales de alguno de sus componentes internos. 

***

Este es el algoritmo a ejecutar. Vamos a estudiar el diseño de un computador de propósito especifico, capaz de contar el número de unos que hay  en un determinado  numero binario. 

El algoritmo  que realizará será: 
[REVISAR TRANSPARENCIAS]

La ruta de datos deberá ser capaz de: 

  * Realizar las operaciones: ADD(o INC), AND, SHR

  * Almacenar 4 valores intermedios

  * Detectar si un valor es 0 

***



