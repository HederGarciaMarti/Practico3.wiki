5)¿Qué es una wiki?
Una wiki es un espacio editable colaborativo que permite almacenar información organizada.
¿Para que suele usarse?
La wiki de un repositorio se suele usar para:
-Documentación técnica del proyecto.
-Instrucciones de instalación y configuración.
-Manuales de usuario.
-Descripción de la arquitectura del sistema.
-Guías para desarrolladores que quieran colaborar.
-Historial de cambios o decisiones del equipo.
6)diferencia entre memoria dinámica y estática
La memoria estática es la que se reserva cuando estás compilando el programa, y se usa cuando ya sabes el espacio que necesitaras y se libera cuando el programa termina o sale de la función mientras que la memoria dinámica reserva cuando el programa esta en ejecución esto te sirve cuando no sabes el espacio que vas a necesitar
¿Cuáles son las características de cada una?
Memoria Estática
-Se reserva en el momento de compilar (antes de que el programa empiece a correr).
-El tamaño es fijo, no se puede cambiar después.
-Se libera automáticamente cuando el programa termina (o cuando se sale de la función si es local).
-Fácil de usar, ideal cuando ya sabes cuánto vas a necesitar.
-Se usa para variables globales, locales o arrays con tamaño fijo.
Memoria Dinámica
-Se reserva mientras el programa se está ejecutando.
-El tamaño lo decidís en tiempo real, incluso puede cambiar con realloc.
-No se libera sola, vos tenes que hacerlo con free().
-Más flexible, pero requiere más cuidado.
-Se usa con funciones como malloc, calloc, realloc.
¿En qué casos se debe usar cada una?
Memoria estática: cuando el tamaño es fijo y conocido.
Memoria dinámica: cuando el tamaño es variable o no lo sabes de entrada.