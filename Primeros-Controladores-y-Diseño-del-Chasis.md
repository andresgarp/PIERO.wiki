Para esta semana se nos pidió realizar un primer controlador muy simple que dependiendo de la medida del sensor modificase la velocidad de las ruedas de forma que sirva para esquivar objetos. Para ello si detecta un obstáculo el sensor izquierdo se deberá frenar la rueda derecha para así girar evitándolo, e igual con el sensor derecho. Además también nos piden realizar un control para los leds en función del valor de los sensores, de forma que ayude a señalizar visualmente la acción que se está realizando.

Por otra parte, aprovechando que ya han llegado todos los dispositivos hemos estado toda la semana diseñando el chasis del robot. La carcasa donde se colocarán y montarán todas las partes buscando un funcionamiento óptimo sin olvidar la estética.

### ÍNDICE
1. [Controladores](https://github.com/Escuela-de-Ingenierias-Industriales/Seguimiento_Individual-010000010100011101010000/wiki/Primeros-Controladores-y-Dise%C3%B1o-del-Chasis#controladores)
   - [Señalización Luces](https://github.com/Escuela-de-Ingenierias-Industriales/Seguimiento_Individual-010000010100011101010000/wiki/Primeros-Controladores-y-Dise%C3%B1o-del-Chasis#se%C3%B1alizaci%C3%B3n-luces)
   - [Controlador Motor](https://github.com/Escuela-de-Ingenierias-Industriales/Seguimiento_Individual-010000010100011101010000/wiki/Primeros-Controladores-y-Dise%C3%B1o-del-Chasis#controlador-motor)

2. [Chasis del PIERO](https://github.com/Escuela-de-Ingenierias-Industriales/Seguimiento_Individual-010000010100011101010000/wiki/Primeros-Controladores-y-Dise%C3%B1o-del-Chasis#chasis-del-piero)

# Controladores
Como hemos comentado tendremos que hacer dos controladores, que como entrada tengan la señal que nos proporciona el sensor de distancia y como salida la señal adaptada que van a recibir los leds o los motores. De forma que el modelo en general sería la siguiente imagen.

![Imagen del modelo de Simulink donde se usan dos controladores para los Leds y los motores](https://github.com/Escuela-de-Ingenierias-Industriales/Seguimiento_Individual-010000010100011101010000/blob/master/Imagenes/2_PrimerosControladores/EvitaParedes.png)

Los subsistemas ***Sensores, Motores y Leds*** son los [modelos hechos en clase](https://github.com/Escuela-de-Ingenierias-Industriales/Seguimiento_Individual-010000010100011101010000/wiki/Primeros-modelos-en-Simulink#modelos-hechos-en-clase) que se encuentran en la página anterior.

> [Modelo de Simulink Evita_Paredes.slx](https://github.com/Escuela-de-Ingenierias-Industriales/Seguimiento_Individual-010000010100011101010000/blob/master/Tareas/2_Primeros_Controladores/EvitaParedes.slx)

## Señalización Luces
El primer controlador que hemos implementado es un subsistema que dependiendo de la distancia enciende el Led con un color u otro:
* Distancia < 10 cm: Led Rojo Parpadeante
* Distancia entre 10 y 25 cm: Led Rojo Fijo
* Distancia entre 25 y 100 cm: Led Verde Fijo
* Distancia > 100 cm: Led Verde Parpadeante

![Imagen del controlador Señalización Luces](https://github.com/Escuela-de-Ingenierias-Industriales/Seguimiento_Individual-010000010100011101010000/blob/master/Imagenes/2_PrimerosControladores/Se%C3%B1alizacionLuces.png)

## Controlador Motor
La lógica de este motor es muy simple, únicamente se usa un multiplexor y demultiplexor para conectar el sensor izquierdo con la rueda derecha y el sensor derecho con la rueda izquierda. De forma que al detectar un obstáculo por uno de los sensores, la rueda que se frene sea la opuesta.

![Imagen del controlador de los motores](https://github.com/Escuela-de-Ingenierias-Industriales/Seguimiento_Individual-010000010100011101010000/blob/master/Imagenes/2_PrimerosControladores/ControladorMotor.png)

En caso de hacer falta se podría implementar una ganancia o una saturación para limitar o suavizar la señal.

# Chasis del PIERO
Durante toda la semana también se ha estado diseñando en Solidworks el chasis del robot. Para ello se han medido todos los dispositivos y se ha ido diseñando en base a ellos. La inspiración principal han sido los robots del aula y los populares robots Roomba.

El primer croquis de como se buscaba que fuera el PIERO es el siguiente:

![Croquis PIERO](https://github.com/Escuela-de-Ingenierias-Industriales/Seguimiento_Individual-010000010100011101010000/blob/master/Imagenes/3_ChasisPIERO/CroquisPIERO.jpg)

Con esa idea en mente se ha ido diseñando todo obteniendo el siguiente chasis:
![Chasis PIERO Isométrica](https://github.com/Escuela-de-Ingenierias-Industriales/Seguimiento_Individual-010000010100011101010000/blob/master/Imagenes/3_ChasisPIERO/ChasisIsometrica.png)
![Chasis PIERO Arriba](https://github.com/Escuela-de-Ingenierias-Industriales/Seguimiento_Individual-010000010100011101010000/blob/master/Imagenes/3_ChasisPIERO/ChasisArriba.png)
![Chasis PIERO Debajo](https://github.com/Escuela-de-Ingenierias-Industriales/Seguimiento_Individual-010000010100011101010000/blob/master/Imagenes/3_ChasisPIERO/ChasisDebajo.png)

Para visualizar mejor como quedaría el robot montado se han descargado modelos de los diferentes dispositivos de internet y se han adaptado a la medida de los nuestros (a excepción de los motores que sí que los diseñamos nosotros).
> [Enlace modelo Arduino Mega 2560](https://grabcad.com/library/arduino-mega-2560-8)

> [Enlace modelo soporte baterías](https://grabcad.com/library/battery-holder-3x18650-1)

> [Enlace modelo driver L298N](https://grabcad.com/library/h-bridge-l298n-1)

> [Enlace modelo rueda](https://grabcad.com/library/llanta-amarilla-1)

> [Enlace modelo sonar](https://grabcad.com/library/hc-sr04-sonar-1)

> [Enlace modelo switch](https://grabcad.com/library/small-switch-1)

> [Enlace modelo VL530LX](https://grabcad.com/library/vl53l0x-laser-distance-sensor-1)

> [Enlace modelo sensor de voltaje](https://grabcad.com/library/volt-meter-1)

> [Enlace modelo sensor de batería](https://grabcad.com/library/voltage-sensor-1)

Finalmente obteniendo así el siguiente modelo 3D que representa la idea que se buscará que tenga el PIERO

![PIERO Isométrica](https://github.com/Escuela-de-Ingenierias-Industriales/Seguimiento_Individual-010000010100011101010000/blob/master/Imagenes/3_ChasisPIERO/PIEROIsometrica.png)
![PIERO Arriba](https://github.com/Escuela-de-Ingenierias-Industriales/Seguimiento_Individual-010000010100011101010000/blob/master/Imagenes/3_ChasisPIERO/PIEROArriba.png)
![PIERO Debajo](https://github.com/Escuela-de-Ingenierias-Industriales/Seguimiento_Individual-010000010100011101010000/blob/master/Imagenes/3_ChasisPIERO/PIERODebajo.png)

Recalcar que la rueda loca no esta en este último modelo más completo pero sí que está preparado su montaje debajo de las baterías.

Aprovechando las herramientas de SolidWorks también se ha hecho croquis de las diferentes partes que se han diseñado. Tanto el chasis como la tapa superior y la cubierta inferior.
> [Croquis Chasis](https://github.com/Escuela-de-Ingenierias-Industriales/Seguimiento_Individual-010000010100011101010000/blob/master/Imagenes/3_ChasisPIERO/Chasis_1.0.pdf)

> [Croquis Tapa](https://github.com/Escuela-de-Ingenierias-Industriales/Seguimiento_Individual-010000010100011101010000/blob/master/Imagenes/3_ChasisPIERO/Tapa.pdf)

> [Croquis Cubierta Inferior](https://github.com/Escuela-de-Ingenierias-Industriales/Seguimiento_Individual-010000010100011101010000/blob/master/Imagenes/3_ChasisPIERO/CubiertaInferior.pdf)