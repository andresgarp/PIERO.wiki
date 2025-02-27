Esta primera semana nos plantearon una tarea tipo puzle donde cada componente del grupo debía investigar acerca de un elemento de los que se van a usar a lo largo de todo el proyecto. En mi caso es el estudio de los diferentes componentes físicos del robot.

### ÍNDICE
* [Dispositivos del robot](https://github.com/Escuela-de-Ingenierias-Industriales/Seguimiento_Individual-010000010100011101010000/wiki/Partes-del-PIERO#dispositivos-del-robot)
  - [Arduino ATmega 2560](https://github.com/Escuela-de-Ingenierias-Industriales/Seguimiento_Individual-010000010100011101010000/wiki/Partes-del-PIERO#arduino-atmega-2560)
  - [Sensores](https://github.com/Escuela-de-Ingenierias-Industriales/Seguimiento_Individual-010000010100011101010000/wiki/Partes-del-PIERO#sensores)
  - [Actuadores](https://github.com/Escuela-de-Ingenierias-Industriales/Seguimiento_Individual-010000010100011101010000/wiki/Partes-del-PIERO#actuadores)
  - [Otros elementos](https://github.com/Escuela-de-Ingenierias-Industriales/Seguimiento_Individual-010000010100011101010000/wiki/Partes-del-PIERO#otros-elementos)

# Dispositivos del robot

Primero de todo vamos a conocer los diferentes componentes que formarán el robot. Para conocer los diferentes dispositivos de nuestro PIERO vamos a dividirlos en **sensores** y **actuadores**. Pero primeramente vamos a ver el controlador encargado de toda la lógica.

### Arduino ATmega 2560
Este controlador Arduino será el encargado de dirigir al resto de dispositivos para que el PIERO se comporte de la manera que hemos programado.
> [Enlace de compra de la ATmega 2560](https://es.aliexpress.com/item/4001027660428.html?spm=a2g0o.order_list.order_list_main.9.5ec4194d6XHKfr&gatewayAdapt=glo2esp)

Alguna información relevante para su programación y montaje esta contenida en los respectivos *datasheets*:
> [Datasheet](https://github.com/Escuela-de-Ingenierias-Industriales/pierogrupal-lr2024grupo05/blob/master/Datasheets/Arduino%20Mega%202560-datasheet.pdf)

> [Pinout](https://github.com/Escuela-de-Ingenierias-Industriales/pierogrupal-lr2024grupo05/blob/master/Datasheets/Arduino%20Mega%202560-pinout.pdf)


En resumen, el controlador tiene cuatro tipos de pines de entrada/salida: entradas y/o salidas analógicas y entradas y/o salidas digitales. En el archivo *pinout* está indicado de que tipo es cada pin. Remarcar que las salidas digitales hay algunos especiales preparados para PWM (Pulse Width Modulated), estos están indicados con las siglas correspondientes o con el símbolo "~" como en el documento del pinout.
Para el proyecto las entradas/salidas que se usarán serán:
* **Entradas analógicas:**
  - Sonar
  - Sensor de batería
* **Entradas digitales:**
  - Encoder de los motores (como interrupción)
* **Salidas digitales:**
  - Motores (PWM)
  - Led (PWM)

### Sensores
Para que nuestro robot pueda conocer parte del entorno y aspectos relevantes de sus componentes internos haremos uso de los diferentes sensores:

- **2 Sonar US-016:** Para poder medir a que distancia están los objetos que tiene en frente.
  > [Enlace de compra de los US-016](https://es.aliexpress.com/item/4000955640400.html?spm=a2g0o.order_list.order_list_main.44.5ec4194d6XHKfr&gatewayAdapt=glo2esp)

  > [Guía de uso](https://github.com/Escuela-de-Ingenierias-Industriales/pierogrupal-lr2024grupo05/blob/master/Datasheets/Sonar%20US-016-datasheet.pdf)

- **3 Sensores de distancia laser VL53L0X:** Alternativa a los sensores anteriores donde también se usa el tiempo de vuelo, pero en este caso con un laser. Útil tener dos para entornos ruidosos o con mucha exposición de luz solar.
  > [Enlace de compra de los VL53L0X](https://es.aliexpress.com/item/1005006293224896.html?spm=a2g0o.order_list.order_list_main.15.5ec4194d6XHKfr&gatewayAdapt=glo2esp)

  > [Datasheet](https://github.com/Escuela-de-Ingenierias-Industriales/pierogrupal-lr2024grupo05/blob/master/Datasheets/Sensor%20laser%20VL53L0X-datasheet.pdf)

- **Voltímetro:** Para saber en todo momento la tensión de las baterías, y poder monitorizar su descarga.
  > [Enlace de compra del voltímetro](https://es.aliexpress.com/item/32922905194.html?spm=a2g0o.order_list.order_list_main.32.5ec4194d6XHKfr&gatewayAdapt=glo2esp)

- **Sensor de batería:** Para traducir al controlador el estado de la batería, y así poder programar acciones en función de esta.
  > [Enlace de compra del sensor de batería](https://es.aliexpress.com/item/1005006385487339.html?spm=a2g0o.order_list.order_list_main.80.5ec4194d6XHKfr&gatewayAdapt=glo2esp)

  > [Guía de uso](https://www.luisllamas.es/medir-voltajes-de-hasta-25v-con-arduino-y-fz0430/)


### Actuadores
Los que realmente dan vida al robot, los que logran que se mueva o realice diferentes acciones:

- **2 Motores:** Son los que moveran las ruedas del PIERO, logrando así que se mueva. Además este motor tiene también un enconder, por lo que le permitira al controlador saber la distancia que se ha movido cada rueda (en nuestro caso usaremos de 12V y 170 rpm).
El cableado es:
	- Cable rojo-fuente de alimentación positiva del motor(+)(cambio positivo y negativo del motor, la rotación cambiará)
	- Cable blanco: fuente de alimentación negativa del motor(-)(cambio positivo y negativo del motor, la rotación cambiará)
	- Cable amarillo: retroalimentación de señal (un giro del motor tiene 11 señales)
	- Cable verde: retroalimentación de señal (un giro del motor tiene 11 señales)
	- Cable azul-positivo de la fuente de alimentación del codificador (+)(3,3-5V)
	- Cable negro negativo de la fuente de alimentación del codificador (-)(3,3-5V)

  El rojo y el blanco, que alimentan el motor no irán conectados directamente al controlador, sino que estos se conectarán al driver L298N.

  > [Enlace de compra de los motores](https://es.aliexpress.com/item/1005001279982165.html?spm=a2g0o.order_list.order_list_main.122.5ec4194d6XHKfr&gatewayAdapt=glo2esp)

- **2 Led RGB:** Permitirá realizar diferentes señales visuales dependiendo de la situación. Es un led de accionamiento de cátodo común que se controla mediante entrada PWM, ajustando cada una de las tres entradas (R, G, B) se puede obtener cualquier color.
  > [Enlace de compra del Led RGB](https://es.aliexpress.com/item/1005005992633491.html?spm=a2g0o.order_list.order_list_main.138.5ec4194d6XHKfr&gatewayAdapt=glo2esp)

- **Driver L298N:** Nos permite regular la tensión que le llega en todo momento a los dos motores, para poder así controlar tanto la dirección de giro de cada uno de ellos como la velocidad.
  > [Enlace de compra del L298N](https://es.aliexpress.com/item/1005006208083845.html?spm=a2g0o.order_list.order_list_main.110.5ec4194d6XHKfr&gatewayAdapt=glo2esp)
  
  > [Guía de uso](https://github.com/Escuela-de-Ingenierias-Industriales/pierogrupal-lr2024grupo05/blob/master/Datasheets/L298N%20Motor%20Driver.pdf)
  
  > [Vídeo explicativo](https://www.youtube.com/watch?v=c0L4gNKwjRw)


### Otros elementos
Por último, para completar la lista de todo lo que se usará en este proyecto, vamos a indicar otros elementos que también son necesarios para nuestro robot:

- **3 Pilas 18650:** Todo estara alimentado por tres pilas recargables tamaño 18650.
  > [Enlace para comprar las pilas](https://www.nkon.nl/es/rechargeable/li-ion/18650-size/eve-inr18650-35v-3500mah-10-2a.html)

- **Interruptor ON-ON:** Por último para encender y apagar el robot se usará un interruptor ON-ON de tres pines.
  > [Enlace para comprar el interruptor](https://es.aliexpress.com/item/4000413987958.html?spm=a2g0o.order_list.order_list_main.210.5ec4194d6XHKfr&gatewayAdapt=glo2esp)