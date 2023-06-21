Control de motores paso a paso con arduinoUNO y controladora.

Este código utiliza varios pines del Arduino Uno para realizar las siguientes funciones:

Pines 13 y 12: Configurados como entradas para los botones de subir y bajar respectivamente.
Pines 11 y 10: Configurados como entradas para los interruptores de final de carrera superior e inferior respectivamente.
Pin 4: Configurado como salida para controlar la dirección del motor.
Pin 3: Configurado como salida PWM para controlar la velocidad del motor.
El código realiza las siguientes acciones:

En la función setup(), se configuran los pines y se inicia la comunicación serial a una velocidad de 9600 baudios.

En la función loop(), se verifica el estado de los botones de subir y bajar. Si ambos están en estado bajo, la mesa se detiene gradualmente reduciendo la velocidad. Si solo uno de los botones está presionado, se verifica la dirección y se aumenta la velocidad gradualmente hasta un máximo de 250. Una vez alcanzado este valor, la velocidad se mantiene constante.

Dependiendo de la dirección y el estado de los interruptores de final de carrera, se establece la dirección del motor y se incrementa la velocidad. Además, se envían mensajes a través de la comunicación serial para indicar si la mesa está subiendo o bajando.

Se utiliza un retardo de 100 milisegundos en varias partes del código para lograr una aceleración y desaceleración suave del motor.