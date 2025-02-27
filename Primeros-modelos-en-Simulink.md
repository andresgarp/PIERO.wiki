Durante esta semana hemos tenido que realizar tres modelos en Simulink. Como base, para tener una idea de cómo teníamos que hacerlo, hemos usado un modelo de ejemplo que hizo el profesor en la clase del 20 de septiembre.

> [Modelo de Ejemplo: Parpadeo RGB](https://github.com/Escuela-de-Ingenierias-Industriales/Seguimiento_Individual-010000010100011101010000/blob/master/Ejemplos_Clase/ParpadeoRGB.slx)

### ÍNDICE
1. [Modelo señalización Batería con Leds](https://github.com/Escuela-de-Ingenierias-Industriales/Seguimiento_Individual-010000010100011101010000/wiki/Primeros-modelos-en-Simulink#modelo-se%C3%B1alizaci%C3%B3n-bater%C3%ADa-con-leds)
2. [Modelo movimiento Motores](https://github.com/Escuela-de-Ingenierias-Industriales/Seguimiento_Individual-010000010100011101010000/wiki/Primeros-modelos-en-Simulink#modelo-movimiento-motores)
3. [Modelo Sensores Distancia](https://github.com/Escuela-de-Ingenierias-Industriales/Seguimiento_Individual-010000010100011101010000/wiki/Primeros-modelos-en-Simulink#modelo-sensores-distancia)
4. [Modelos hechos en clase](https://github.com/Escuela-de-Ingenierias-Industriales/Seguimiento_Individual-010000010100011101010000/wiki/Primeros-modelos-en-Simulink#modelos-hechos-en-clase)
   1. [Leds](https://github.com/Escuela-de-Ingenierias-Industriales/Seguimiento_Individual-010000010100011101010000/wiki/Primeros-modelos-en-Simulink#leds)
   2. [Motores](https://github.com/Escuela-de-Ingenierias-Industriales/Seguimiento_Individual-010000010100011101010000/wiki/Primeros-modelos-en-Simulink#motores)
   3. [Sensores distancia](https://github.com/Escuela-de-Ingenierias-Industriales/Seguimiento_Individual-010000010100011101010000/wiki/Primeros-modelos-en-Simulink#sensores-distancia)

## Modelo señalización Batería con Leds
En este primer modelo nos pedían usar el led RGB para señalizar el estado de la batería, donde si esta tenía más de 11.2V que el led estuviese en azul, si estaba entre 11.2V y 11V en rojo y cuando bajase de 11V parpadeando en rojo.

En la aplicación real la información de la batería nos la dará el **sensor de batería**, pero para probar el funcionamiento del modelo usaremos una constante y un deslizador (slider) para poder variar el valor fácilmente durante la simulación. Empleando comparadores y puertas lógicas realizamos el control necesario para seguir las especificaciones requeridas, obteniendo así el modelo de la imagen.

![Modelo en Simulink de la señalización del estado de la batería con un led RGB](https://github.com/Escuela-de-Ingenierias-Industriales/Seguimiento_Individual-010000010100011101010000/blob/master/Imagenes/1_PrimerosModelos/BateriaLeds.png)

> [Archivo de Simulink BateriaLEds.slx](https://github.com/Escuela-de-Ingenierias-Industriales/Seguimiento_Individual-010000010100011101010000/blob/master/Tareas/1_Primeros_Modelos/BateriaLeds.slx)

Como se puede ver en la imagen, hemos dejado preparado la entrada analógica para poder probarlo en un futuro con el sensor de batería

## Modelo movimiento Motores
En este modelo nos pedían modelar las salidas de los motores dependiendo de una entrada numérica que fuese de -255 a +255. Para ello es importante conocer perfectamente el funcionamiento del driver L298N, el cual en la página anterior se facilita un vídeo muy fácil de comprender y una guía de uso. En resumen, la velocidad de giro se controla mediante un pin PWM (Enable), mientras la orientación es alternando dos pines (IN1-IN2 / IN3-IN4). Pero como el pin Enable es más lento que los pines IN1-IN4, este lo dejaremos siempre conectado con la "capucha" que viene con el driver para que se mantenga siempre conectado, y controlaremos tanto la orientación como la velocidad con los pines centrales.

Sabiendo esto, para el modelo, hemos vuelto a poner la entrada con una constante y un deslizador y hemos configurado la lógica para que si es positivo uno de los pines pase el valor de la entrada y si es negativo el otro. Para así tener siempre uno de los dos pines a 0 y el otro con el valor de 0 a 255 que se convertirá a una señal proporcional PWM, donde 255 corresponde a un ciclo de trabajo del 100%.

Con todo eso obtenemos el modelo de la imagen.

![Imagen del modelo de Simulink del control de dos motores en función de una entrada numérica](https://github.com/Escuela-de-Ingenierias-Industriales/Seguimiento_Individual-010000010100011101010000/blob/master/Imagenes/1_PrimerosModelos/MovimientoMotores.png)

> [Archivo de Simulink MovimientoMotores.slx](https://github.com/Escuela-de-Ingenierias-Industriales/Seguimiento_Individual-010000010100011101010000/blob/master/Tareas/1_Primeros_Modelos/MovimientoMotores.slx)

## Modelo Sensores Distancia
En este tercer y último modelo tenemos que calcular la distancia en función de lo que recibimos por los pines del sensor. En mi caso he realizado el del **sonar US-016**, donde la información de la distancia viene por pin "Out" analógico, donde estará entre 0V y VCC. 

Como se dejará el pin "Range" desconectado para que mida hasta 300cm, y hay 1024 escalones a causa de los 10 bits usaremos una ganancia que compense estos valores. Junto a una constante y un deslizador para la entrada podemos obtener el modelo que se puede ver en la imagen.

![Imagen del modelo de Simulink de la medida de la distancia](https://github.com/Escuela-de-Ingenierias-Industriales/Seguimiento_Individual-010000010100011101010000/blob/master/Imagenes/1_PrimerosModelos/SensoresDistancia.png)

> [Archivo de Simulink SensoresDistancia.slx](https://github.com/Escuela-de-Ingenierias-Industriales/Seguimiento_Individual-010000010100011101010000/blob/master/Tareas/1_Primeros_Modelos/SensoresDistancia.slx)

## Modelos hechos en clase
Una vez en clase el profesor nos ha mostrado la manera que él recomienda para hacer estos modelos. Para que quede todo recogido en un mismo lugar voy a adjuntar aquí también los diferentes archivos e imágenes. La principal diferencia es que los ha hecho en vez de como modelos de Simulink, como subsistemas. Así se pueden usar en diferentes modelos todas las veces que hagan falta fácilmente.

### Leds
El de los leds hizo un subsistema para que dependiendo de una entrada de 0-15, al ser 4 bits que fueran los 3 colores del RGB y el cuarto bit el parpadeo. De forma que posteriormente la implementación a la batería únicamente sería adaptar la señal de la batería para que a cada intervalo diera la señal correspondiente a la respuesta solicitada.

![Imagen del subsistema de Simulink de la lógica de los Leds](https://github.com/Escuela-de-Ingenierias-Industriales/Seguimiento_Individual-010000010100011101010000/blob/master/Imagenes/1_PrimerosModelos/Clase_Leds.png)

Para probar/aplicar el subsistema únicamente se incluye a un modelo y se le pasa el número que se quiera poner.

![Imagen de la implementación del subsistema de los Leds a un modelo](https://github.com/Escuela-de-Ingenierias-Industriales/Seguimiento_Individual-010000010100011101010000/blob/master/Imagenes/1_PrimerosModelos/Clase_Leds2.png)

En nuestro caso lo probamos inclusive con el PIERO y funcionaba perfectamente

> [Archivo de Simulink Clase_Leds.slx](https://github.com/Escuela-de-Ingenierias-Industriales/Seguimiento_Individual-010000010100011101010000/blob/master/Tareas/1_Primeros_Modelos/Clase_Leds.slx)

### Motores
En el caso de los motores la lógica es muy similar a la que realizamos nosotros. Pero para evitar usar conmutadores ha usado un bloque llamado *Saturation*.

![Imagen del subsistema de Simulink de la lógica de los motores](https://github.com/Escuela-de-Ingenierias-Industriales/Seguimiento_Individual-010000010100011101010000/blob/master/Imagenes/1_PrimerosModelos/Clase_Motores.png)

Y de nuevo para aplicar el subsistema este debe añadirse a un modelo.

![Imagen de la implementación del subsistema de los motores](https://github.com/Escuela-de-Ingenierias-Industriales/Seguimiento_Individual-010000010100011101010000/blob/master/Imagenes/1_PrimerosModelos/Clase_Motores2.png)

Este también lo probamos (en este caso fue el modelo de mi compañero de grupo Manuel, así que no está depurado) y también funcionaba perfectamente.

> [Archivo de Simulink Clase_MovimientoMotores.slx](https://github.com/Escuela-de-Ingenierias-Industriales/Seguimiento_Individual-010000010100011101010000/blob/master/Tareas/1_Primeros_Modelos/Clase_MovimientoMotores.slx)


### Sensores Distancia
Este no llego a realizarlo en clase, pero el modelo que diseñamos para los sonares estaría bien. Únicamente faltaría incluirlo en un subsistema para poder así implementarlo fácilmente en cualquier modelo.