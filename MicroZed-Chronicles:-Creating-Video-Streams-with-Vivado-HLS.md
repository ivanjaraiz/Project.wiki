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

Con tipo pixel definido, somo capaces de crear el reset de la estructura stream de video para nuestro interfaz. 


  struct video_stream
  {
    struct{
     pixel_type p1;
     pixel_type p2;
     pixel_type p3;
    } data;
   ap_uint<1> user;
   ap_uint<1> last;
  };

Definiendo la estructura habilita a nosotros ser capaces de crear la entrada y salida stream de nuestro modulo HLS. 
En este ejemplo,  vamos  a ver como podemos leer en pixeles, almacenarlos en un buffer cada dos muestras, y entonces tener la salida del dato.

Mientras este es un ejemplo simple, esto demuestra todas las cosas que necesitas para ser capaz de trabajar los ejemplos mas complejos que se requieren en nuestra apliación. 


Vamos a verlo en mas detalle: 
..
usando  la estructura de video_stream previa creada,  podemos usar esto para las variables de entrada y salida en la llamada de la función. 

Para estar seguros de que esto esta implementado  como interfaces stream AXI, podemos usar HLS pragmas para definir el stream_in y el stream_out como AXI stream. Y tb use un HLS pragma 
