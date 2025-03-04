Esta semana, a parte de añadir los láseres al montaje, se ha hecho el control en bucle abierto. Para ello, previamente se han calibrado los encoders de los motores y se ha estudiado la respuesta de estos para las diferentes entradas PWM.

### ÍNDICE
1. [Calibración Encoders](https://github.com/andresgarp/PIERO/wiki/Control-en-Bucle-Abierto#calibraci%C3%B3n-encoders)
2. [Bucle Abierto](https://github.com/andresgarp/PIERO/wiki/Control-en-Bucle-Abierto#bucle-abierto)
   - [Rampa Motores](https://github.com/andresgarp/PIERO/wiki/Control-en-Bucle-Abierto#rampa-motores)
   - [Controlador BA](https://github.com/andresgarp/PIERO/wiki/Control-en-Bucle-Abierto#controlador-ba)


# Calibración Encoders
Lo primero para poder hacer el bucle abierto es saber como responde el sistema para las diferentes entradas que se le proporcionan. Para ello hemos usado los encoders de los motores, los cuales al girar el eje del motor aumentan o reducen una cuenta (tics) la cual se puede usar para saber las veces que han girado. Para convertir estos *tics* a *metros* hemos usado una ganancia. En esta sabiendo el diámetro de la rueda (69 mm) calculamos el perímetro

  - 2π·radio = π·Diámetro

y lo dividimos por el número total de tics que tiene el motor:

  - π·Diámetro / Tics

Con eso obtenemos el siguiente subsistema que hemos llamado EncoderDistancia:

![EncoderDistancia](https://github.com/user-attachments/assets/35a2862c-0084-41cf-9e09-d9e09d697990)
> Todos los pines del PIERO se pueden ver más a detalle en ["Conexión sensores y actuadores"](https://github.com/andresgarp/PIERO/wiki/Montaje-del-PIERO#conexi%C3%B3n-sensores-y-actuadores)

Para ajustar la ganancia (ya que de primeras no sabíamos el número de tics de los encoders), hemos usado un modelo que hemos llamado "CalibracionEncoders", donde hacíamos al Piero moverse exactamente 4 metros para así calibrar con precisión los encoders.

![CalibracionEncoders](https://github.com/user-attachments/assets/5a034c57-829a-45a6-b68e-6bb5ba1c103f)
> Se puede observar que a la rueda izquierda se le introduce al PWM un valor menor que a la derecha. Esto es para forzar a que vaya en línea recta y así tener medidas más precisas, ya que la rueda izquierda va ligeramente más deprisa que la derecha.

En funcionamiento podríamos ver como con estos valores calibrados el PIERO se comporta exactamente de la forma deseada.

https://github.com/user-attachments/assets/d8ba01ca-1797-424f-a4f7-99711726834b


# Bucle Abierto
Una vez ya están los encoders calibrados, modificamos el subsistema anterior para que nos proporcione la velocidad. Para ello únicamente debemos añadir un derivador discreto. Obteniendo así el subsistema "EncoderVelocidad":

![EncoderVelocidad](https://github.com/user-attachments/assets/658dd02f-7fe0-4af8-89db-c49b8ea8ee37)

Como siempre vamos a usar los encoders junto a los motores, vamos a unificarlos ambos en un subsistema al cual represente todo el Hardware del movimiento del PIERO (PieroHW):

![PieroHW](https://github.com/user-attachments/assets/f30bf101-cf21-4e89-9183-23395160870b)

Este subsistema será el que usaremos tanto en el control del bucle abierto, como previamente para obtener la respuesta de estos frente a las diferentes entradas.

## Rampa Motores
Como hemos comentado anteriormente, para poder hacer un buen control en bucle abierto debemos conocer como responden los motores ante las diferentes entradas. Para ello se ha diseñado un modelo donde la entrada sea una rampa que vaya de -255 a 255 y la salida sea la velocidad de los motores.

La señal de entrada en cuestión es:

![Rampa](https://github.com/user-attachments/assets/56efbd75-9d39-432f-a1a0-06b1c6029a92)


Para poder almacenar y usar los diferentes valores que obtengamos guardamos los datos en el espacio de trabajo de Matlab con el bloque "to workspace". En conjunto, todo el modelo "RampaMotores" sería el siguiente:

![RampaMotores](https://github.com/user-attachments/assets/aaca51b9-8ab5-4ad4-b317-b2aa6f531b33)

Si visualizamos la salida con el *Scope* podemos ver gráficamente como es dicha respuesta.

![Salida RampaMotores](https://github.com/user-attachments/assets/692e403c-3051-4712-8b99-661a9bbddb9f)

Abajo está la señal de entrada, y arriba está la respuesta de ambos motores. La amarilla se corresponde al motor izquierdo y la azul al derecho.


## Controlador BA
Una vez guardamos dicha información es muy fácil hacer el control en bucle abierto. Para ello usamos el bloque 1-D Lookup Table para cada uno de los motores.

![ControlerBA](https://github.com/user-attachments/assets/510e3714-b6c0-447b-93e5-926417ffd551)

En estos hemos puesto los diferentes valores que hemos obtenido anteriormente, donde relacionamos las diferentes velocidades con sus entradas correspondientes.

![Lookup table motor izquierda](https://github.com/user-attachments/assets/382bb55f-7b05-4229-96e7-ade92144ad5d)

Para probar el funcionamiento del subsistema del controlador hemos hecho un modelo "*ControlBA*", en el cual le indicamos una velocidad objetivo y mostramos el valor PWM que el controlador proporciona al PIERO y la velocidad de salida de los motores.

![image](https://github.com/user-attachments/assets/f764281d-aca9-44b4-abd2-d1b1ae2e3643)

Como se puede observar, el PWM que se le proporciona a cada motor es diferente y hemos obtenido en ambos una velocidad muy cercana a la velocidad objetivo. Por tanto, el controlador en BA funciona perfectamente


