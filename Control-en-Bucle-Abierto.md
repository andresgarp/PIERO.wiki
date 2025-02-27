Esta semana, a parte de añadir los láseres al montaje, se ha hecho el control en bucle abierto. Para ello, previamente se han calibrado los encoders de los motores y se ha estudiado la respuesta de estos para las diferentes entradas PWM.

### ÍNDICE
1. [Calibración Encoders](https://github.com/Escuela-de-Ingenierias-Industriales/Seguimiento_Individual-010000010100011101010000/wiki/Control-en-Bucle-Abierto/#calibraci%C3%B3n-encoders)
2. [Bucle Abierto](https://github.com/Escuela-de-Ingenierias-Industriales/Seguimiento_Individual-010000010100011101010000/wiki/Control-en-Bucle-Abierto/#bucle-abierto)
   - [Rampa Motores](https://github.com/Escuela-de-Ingenierias-Industriales/Seguimiento_Individual-010000010100011101010000/wiki/Control-en-Bucle-Abierto#rampa-motores)
   - [Controlador BA](https://github.com/Escuela-de-Ingenierias-Industriales/Seguimiento_Individual-010000010100011101010000/wiki/Control-en-Bucle-Abierto#controlador-ba)


# Calibración Encoders
Lo primero para poder hacer el bucle abierto es saber como responde el sistema para las diferentes entradas que se le proporcionan. Para ello hemos usado los encoders de los motores, los cuales al girar el eje del motor aumentan o reducen una cuenta (tics) la cual se puede usar para saber las veces que han girado. Para convertir estos *tics* a *metros* hemos usado una ganancia. En esta sabiendo el diámetro de la rueda (69 mm) calculamos el perímetro

  - 2π·radio = π·Diámetro

y lo dividimos por el número total de tics que tiene el motor:

  - π·Diámetro / Tics

Con eso obtenemos el siguiente subsistema que hemos llamado EncoderDistancia:

![EncoderDistancia](https://github.com/user-attachments/assets/a3be80c1-0e2a-4abe-b4f0-0634b3d27e7a)
> Todos los pines del PIERO se pueden ver más a detalle en ["Conexión sensores y actuadores"](https://github.com/Escuela-de-Ingenierias-Industriales/Seguimiento_Individual-010000010100011101010000/wiki/Montaje-del-PIERO#conexi%C3%B3n-sensores-y-actuadores)

Para ajustar la ganancia (ya que de primeras no sabíamos el número de tics de los encoders), hemos usado un modelo que hemos llamado "CalibracionEncoders", donde hacíamos al Piero moverse exactamente 4 metros para así calibrar con precisión los encoders.

![CalibracionEncoders](https://github.com/user-attachments/assets/31874daf-ca5a-486c-97f1-d53459bfa944)
> Se puede observar que a la rueda izquierda se le introduce al PWM un valor menor que a la derecha. Esto es para forzar a que vaya en línea recta y así tener medidas más precisas, ya que la rueda izquierda va ligeramente más deprisa que la derecha.

En funcionamiento podríamos ver como con estos valores calibrados el PIERO se comporta exactamente de la forma deseada.

https://github.com/user-attachments/assets/f93adad7-7180-45f2-8de2-01ab77aaa61e


# Bucle Abierto
Una vez ya están los encoders calibrados, modificamos el subsistema anterior para que nos proporcione la velocidad. Para ello únicamente debemos añadir un derivador discreto. Obteniendo así el subsistema "EncoderVelocidad":

![EncoderVelocidad](https://github.com/user-attachments/assets/f43b377a-1bb6-4fa8-a29c-2999613f558d)

Como siempre vamos a usar los encoders junto a los motores, vamos a unificarlos ambos en un subsistema al cual represente todo el Hardware del movimiento del PIERO (PieroHW):

![PieroHW](https://github.com/user-attachments/assets/5a2b6fc8-5b15-465c-b919-c68c5f8ad8b0)

Este subsistema será el que usaremos tanto en el control del bucle abierto, como previamente para obtener la respuesta de estos frente a las diferentes entradas.

## Rampa Motores
Como hemos comentado anteriormente, para poder hacer un buen control en bucle abierto debemos conocer como responden los motores ante las diferentes entradas. Para ello se ha diseñado un modelo donde la entrada sea una rampa que vaya de -255 a 255 y la salida sea la velocidad de los motores.

La señal de entrada en cuestión es:

![Rampa](https://github.com/user-attachments/assets/14581fc2-083c-4143-acb4-c71b9f3433d1)


Para poder almacenar y usar los diferentes valores que obtengamos guardamos los datos en el espacio de trabajo de Matlab con el bloque "to workspace". En conjunto, todo el modelo "RampaMotores" sería el siguiente:

![RampaMotores](https://github.com/user-attachments/assets/29ece568-7dfe-4f07-bd23-0c7dcb30e92d)

Si visualizamos la salida con el *Scope* podemos ver gráficamente como es dicha respuesta.

![Salida RampaMotores](https://github.com/user-attachments/assets/8275911c-bc51-48f6-8b86-ca4eddace8f3)

Abajo está la señal de entrada, y arriba está la respuesta de ambos motores. La amarilla se corresponde al motor izquierdo y la azul al derecho.


## Controlador BA
Una vez guardamos dicha información es muy fácil hacer el control en bucle abierto. Para ello usamos el bloque 1-D Lookup Table para cada uno de los motores.

![ControlerBA](https://github.com/user-attachments/assets/2838397e-e30d-4e70-a042-0459a6a914fa)

En estos hemos puesto los diferentes valores que hemos obtenido anteriormente, donde relacionamos las diferentes velocidades con sus entradas correspondientes.

![Lookup table motor izquierda](https://github.com/user-attachments/assets/8079960b-ff78-4a50-bfe1-4f8ca173dba8)

Para probar el funcionamiento del subsistema del controlador hemos hecho un modelo "*ControlBA*", en el cual le indicamos una velocidad objetivo y mostramos el valor PWM que el controlador proporciona al PIERO y la velocidad de salida de los motores.

![{B19A51EE-9587-484C-8155-39C4781AFA48}](https://github.com/user-attachments/assets/1301ba68-97aa-42e4-a228-11455c9d30eb)

Como se puede observar, el PWM que se le proporciona a cada motor es diferente y hemos obtenido en ambos una velocidad muy cercana a la velocidad objetivo. Por tanto, el controlador en BA funciona perfectamente


