# Especificación y Requerimientos del sistema.
##Funcionalidades: ELSBike tendrá las siguientes funcionalidades:
1. Reconocimiento y verificación del usuario en una base de datos montada en la red. 
1. El sistema registrará el estado de préstamo, el cual iniciará al identificarse satisfactoriamente en una estación y finalizará al volverse a identificar en otra.
1. Activa o desactiva un sistema de seguridad en el sitio donde se ubicará la bicicleta en el momento el estado de préstamo o devolución sea marcado como exitoso por la plataforma.
1. Se intercomunicará con distintas estaciones para hacer un seguimiento del uso de las bicicletas. Así como la disponibilidad de bicicletas o necesidad de reabastecimiento de ellas.
1. Informará al usuario mediante una pantalla(matriz de leds RGB o sonido) el número de bicicleta asignada para el préstamo. Así mismo, informará mediante una luz verde las validaciones correctas de usuario y con una roja las incorrectas.
1. Guardará información estadística en la base de datos para la evaluación y el mantenimiento del sistema.

## Elementos Hardware a utilizar:
1.  Comunicación NFC:
Para la identificación de los usuarios mediante las tarjetas personales, se utilizará el sensor PN512 NFC integrado en la tarjeta de desarrollo MatrixCreator.

![NFC](http://fotos.subefotos.com/8d333250362f7285ef8fb1a19c630fd1o.jpg)


1. Sistema de bloqueo electromecánico por slots:
En cada uno de los compartimentos donde se ubican las bicicletas habrá una cerradura que funciona a partir del principio  de atracción entre un electroimán y una placa metálica, en este proyecto se usará una cerradura del modo “Fail Secure” en el cual mientras no haya una activación que cree una corriente eléctrica en el dispositivo no se abrirá.
1. Sistema de detección de bicicletas por slots:
Como sistema de apoyo al bloqueo electromecánico se dispondrá en cada sitio dispuesto para el parqueo de la bicicleta un sensor de presión para confirmar que la ubicación se encuentra disponible para guardar o retirar una bicicleta en ese espacio. Para el sensado de esto se hace uso de un piezoeléctrico. 
1. Interfaz de usuario:
En primer medida, se utilizará la matriz de leds RGB disponible en la MatrixCreator para informar al usuario la validación CORRECTA o INCORRECTA al pasar la tarjeta por el sensor NFC. Así, un círculo verde prenderá cuando la validación(ya sea préstamo o devolución) se haga de forma satisfactoria, y un círculo rojo cuando existan errores o sea inválido el proceso de identificación.
Adicionalmente, se dispondrá de otra matriz de leds para mostrar el número de bicicleta asignada cuando la validación en el préstamo sea satisfactoria. Estos mecanismos de información al usuario podrán modificarse(sonido, pantalla  lcd, luces en los slots de bicicletas, etc)

![MatrixLEd](http://fotos.subefotos.com/434320e9b9ccbad00515798384ad72ebo.png)         ![Pantalla LCD](http://fotos.subefotos.com/64c133a25ddca522b808a7f1f6d50093o.png)



