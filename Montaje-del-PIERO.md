Con el chasis ya impreso, esta semana hemos podido montar todos los componentes en el PIERO y probar su funcionamiento con los primeros programas que hicimos las pasadas semanas.

### ÍNDICE
1. [Tuercas y tornillos](https://github.com/Escuela-de-Ingenierias-Industriales/Seguimiento_Individual-010000010100011101010000/wiki/Montaje-del-PIERO#tuercas-y-tornillos)
2. [Cableado](https://github.com/Escuela-de-Ingenierias-Industriales/Seguimiento_Individual-010000010100011101010000/wiki/Montaje-del-PIERO#cableado)
   - [Circuito 12V](https://github.com/Escuela-de-Ingenierias-Industriales/Seguimiento_Individual-010000010100011101010000/wiki/Montaje-del-PIERO#circuito-12v)
   - [Conexión sensores y actuadores](https://github.com/Escuela-de-Ingenierias-Industriales/Seguimiento_Individual-010000010100011101010000/wiki/Montaje-del-PIERO#conexi%C3%B3n-sensores-y-actuadores)

# Tuercas y tornillos
El primer paso de todos era atornillas los diferentes componentes al chasis. Si se observan las imágenes del chasis, o los croquis de este, se podrá observar que hay una gran variedad de agujeros ya preparados donde irán los diferentes sensores. Todos estos huecos se han diseñado previamente con la idea de usar tuercas de inserción roscadas.
> [Enlace de compra de las tuercas y los tornillos usados](https://es.aliexpress.com/item/1005005966227978.html?spm=a2g0o.order_list.order_list_main.4.2df3194dWKJuZN&gatewayAdapt=glo2esp)

Para nuestro PIERO se han usado M2x3x3.2, M2x4x3.2, M2.5x3x3.5 y M3x5x4. El montaje de estas tuercas es muy simple, únicamente debe introducirse por los agujeros preparados aplicándole calor, en nuestro caso para el calor se ha usado un soldador.

<img src="https://github.com/Escuela-de-Ingenierias-Industriales/Seguimiento_Individual-010000010100011101010000/blob/master/Imagenes/5_MontajePIERO/Tuerca%20de%20Inserci%C3%B3n.jpg" height="400">

<img src="https://github.com/Escuela-de-Ingenierias-Industriales/Seguimiento_Individual-010000010100011101010000/blob/master/Imagenes/5_MontajePIERO/Tornillo%20roscado%20en%20tuerca%20de%20inserci%C3%B3n.jpg" height="400">

> Tuerca M3x5x4 y tornillo M3 de la cubierta inferior

> [Medidas de las tuercas y los tornillos](https://github.com/Escuela-de-Ingenierias-Industriales/Seguimiento_Individual-010000010100011101010000/blob/master/Imagenes/5_MontajePIERO/Medidas%20Tuercas%20y%20Tornillos.jpg)

Los componentes que se han montado con cada tipo de tuerca son
* **M2x3x3.2**
  - Sensores de distancia sonar US016 2x(2 tornillos)

* **M2x4x3.2**
  - LEDs 2x(2 tornillos)

* **M2.5x3x3.5**
  - Sensores de distancia láser VL53L0X (2 tornillos)
  - Arduino Mega 2560 (4 tornillos)

* **M3x5x4**
  - Driver L298N (4 tornillos)
  - Portabaterías (2 tornillos)
  - Voltímetro (2 tornillos)
  - Sensor de batería (1 tornillo)
  - Cubierta Inferior (3 tornillos)

# Cableado
El cableado se divide principalmente en dos. La parte de alimentación donde está el circuito de 12V que alimenta las baterías, y la parte de la lógica proveniente del controlador, donde se conectan todos los pines.

## Circuito 12V
Este circuito es alimentado por las tres pilas 18650 y su principal función es alimentar al controlador y a los motores mediante el driver L298N. Además, para tener una referencia visual y poder informar al Arduino Mega el estado de las baterías se usa un voltímetro y un sensor de batería. Por último, para encender y apagar el robot también se añade un interruptor.

Todo esto se puede visualizar claramente en el siguiente esquema.

![Esquema circuito 12V](https://github.com/Escuela-de-Ingenierias-Industriales/Seguimiento_Individual-010000010100011101010000/blob/master/Imagenes/5_MontajePIERO/Esquema%20Circuito%2012V.png)

Como se puede observar, todos los componentes están en paralelos a excepción, evidentemente del interruptor. Así mismo, se usará un conversor de corriente continua a corriente continua (DC-DC) que adapte los 12V del circuito a 7.5V para el Arduino, para asegurar que la tensión se encuentra siempre en el rango recomendado de entre 7V y 12V y evitar saturar el regulador.
También se puede observar todos los pines/cables a los que se conectará en cada componente.
> Como el conversor se ha pedido más tarde, mientras este llega se usará el driver para proporcionar una alimentación de 5V en defecto de los 7.5V

## Conexión sensores y actuadores

Todos los sensores y actuadores que requieren alimentación se les proporciona desde la Arduino Mega 2560, a excepción de los encoders que por cercanía se conectan directamente al L298N. Veamos con detalle donde se conecta cada componente.

| **DISPOSITIVO**            | **VCC** | **GND** | **OTROS PINES**| &nbsp; | &nbsp; | &nbsp; | &nbsp; | &nbsp; |
|----------------------------|---------|---------|-----------------| - | - | - | - | - |
| **Sonar Izquierdo**        | 5V      | ✓       | Out: A1 (Verde) | Range: X | &nbsp; |  &nbsp; | &nbsp; | &nbsp; |
| **Sonar Derecho**          | 5V      | ✓       | Out: A2 (Verde) | Range: X | &nbsp; | &nbsp; | &nbsp; | &nbsp; |
| **Encoder Izquierdo**      | L298N   | L298N   | Amarillo: 3     | Verde: 2  | &nbsp; | &nbsp; | &nbsp; | &nbsp; |
| **Encoder Derecho**        | L298N   | L298N   | Amarillo: 18    | Verde: 19 | &nbsp; | &nbsp; | &nbsp; | &nbsp; |
| **Sensor Laser Izquierdo** | 3.3V    | ✓       | SCL: 21 | SDA: 20 | GPIO1: X | XSHUT: 48 | &nbsp; | &nbsp; |
| **Sensor Laser Centro**    | 3.3V    | ✓       | SCL: 21 | SDA: 20 | GPIO1: X | XSHUT: 50 | &nbsp; | &nbsp; |
| **Sensor Laser Derecho**   | 3.3V    | ✓       | SCL: 21 | SDA: 20 | GPIO1: X | XSHUT: 52 | &nbsp; | &nbsp; |
| **Circuito 12V**           | Vin     | X       | X   | &nbsp; | &nbsp; | &nbsp; | &nbsp; | &nbsp; |
| **Led Izquierdo**          | X       | ✓       | R: 11 (Rojo) | G: 12 (Verde) | B: 13 (Azul) | &nbsp; | &nbsp; | &nbsp; |
| **Led Derecho**            | X       | ✓       | R: 8 (Rojo)  | G: 9 (Verde)  | B: 10 (Azul) | &nbsp; | &nbsp; | &nbsp; |
| **Sensor de batería**      | X       | ✓       | SIG: A0 (Amarillo)  | &nbsp; | &nbsp; | &nbsp; | &nbsp; | &nbsp; |
| **L298N**                  | X       | X       | ENA: ON | IN1: 7 (Marrón) | IN2: 6 (Morado) | IN3: 5 (Marrón) | IN4: 4 (Morado) | ENB: ON |

> Esta tabla está actualiza a los modelos a fecha de edición, por tanto puede diferir algún pin con los mostrados en las próximas imágenes.

Entre paréntesis se ha indicado el color del cable de cada pin, los cuales en el montaje se agruparán convenientemente. Para la alimentación se seguirán los siguientes colores:
* **12V**: Rojo
* **5V**: Azul
* **GND**: Negro

Los cables I2C serán:
* **SCL**: Blanco
* **SDA**: Gris

En total todo el cableado del PIERO 1.0 sería el que se puede ver en las imágenes.

<img src="https://github.com/Escuela-de-Ingenierias-Industriales/Seguimiento_Individual-010000010100011101010000/blob/master/Imagenes/5_MontajePIERO/Cableado%20Piero%20Arriba.jpg" height="500">

<img src="https://github.com/Escuela-de-Ingenierias-Industriales/Seguimiento_Individual-010000010100011101010000/blob/master/Imagenes/5_MontajePIERO/Cableado%20Piero%20Debajo.jpg" height="500">

> En la imagen no hay ningún láser montado porque para dicha fecha no hacían falta.


***

> [!NOTE]
> Esta semana debía enviarse el vídeo evitando paredes. Pese a las horas invertidas intentando solucionar un error que volvía loco al robot al conectar los motores no se pudo arreglar a tiempo. Por tanto, dicho contenido se encuentra en la próxima semana.