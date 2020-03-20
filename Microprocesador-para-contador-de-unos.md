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

