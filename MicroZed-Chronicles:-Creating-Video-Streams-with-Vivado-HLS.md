¿Cómo crear un bloque lógico para procesamiento de imagen usando HLS Vivado?

Una de las grandes cosas de la lógica programable la facilidad de crear pipelines de procesamiento de imagen en paralelo. Principalmente, obtenemos un alto sistema de procesamiento de imagen de alto rendimiento. 

A través de los años de este blog, nosotros hemos visto IP's de procesamiento de imagen that come con Vivado, Vivado HLS, y por supuesto, OpenCV libraries. 

Sin embargo, que pasa si nosotros desarrollamos nuestro propio bloque de procesamiento con Vivado HLS?

Creamos un IP custom es realmente simple. La primera cosa que necesitamos hacer es definir las entradas y salidas. 
Para se capaces de integrar estas con nuestro diseño y IP, necesitamos AXI Streaming interface. 

La mejor forma de empezar  es definir nuestro streaming de video. Con este streamin, incluimos: 

   * tLast y tUser- Señales de band side usadas para indicar el inicio de un nuevo frame y una finalización de linea. 

   * Pixels- Single or multiple pixel, cada pixel  de ser tb configurado para el numero de canales que este contiene. 

Para definir este video stream, podemos usar bastantes características desde la Librería de Vivado HLS. 

Lo Primero  de esto es el ap_int.h library. Este permite a nosotros definir variables de longitud de precisión arbitrarea. 
Podemos usar  esta lngitud de precisión arbitrarea para definir el tamaño  de cada elemento de pixel. 

Por ejemplo,  Si tenemos 24 bits de red, green and blue pixel, podemos definir  cada canal de color usando 8 bits. 

Si estamos  trabajando con escala de grises, esto podría ser definido as 12 or 16 bits dependiendo  de el output de la camera. 

      **typedef ap_uint<8> pixel_type;**

