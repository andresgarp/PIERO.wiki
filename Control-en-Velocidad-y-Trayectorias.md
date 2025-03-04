Durante esta semana el objetivo es dejar de indicar la velocidad de cada rueda por separado y únicamente indicarle la velocidad lineal y angular que queremos que tenga.

### ÍNDICE
1. [Control del Vehículo en Velocidad](https://github.com/andresgarp/PIERO/wiki/Control-en-Velocidad-y-Trayectorias#control-del-veh%C3%ADculo-en-velocidad)
   * [Modelo Cinemático](https://github.com/andresgarp/PIERO/wiki/Control-en-Velocidad-y-Trayectorias#modelo-cinem%C3%A1tico)
   * [Odometría](https://github.com/andresgarp/PIERO/wiki/Control-en-Velocidad-y-Trayectorias#odometr%C3%ADa)
2. [Trayectorias](https://github.com/andresgarp/PIERO/wiki/Control-en-Velocidad-y-Trayectorias#trayectorias)
   * [Signal Editor](https://github.com/andresgarp/PIERO/wiki/Control-en-Velocidad-y-Trayectorias#signal-editor)
   * [Stateflow](https://github.com/andresgarp/PIERO/wiki/Control-en-Velocidad-y-Trayectorias#stateflow)
   * [Vídeo](https://github.com/andresgarp/PIERO/wiki/Control-en-Velocidad-y-Trayectorias#v%C3%ADdeo)


# Control del Vehículo en Velocidad
## Modelo Cinemático
La base del control por velocidad es el [control en bucle cerrado](https://github.com/andresgarp/PIERO/wiki/Stateflow-Onramp-y-Control-en-Bucle-Cerrado#control-en-bucle-cerrado) que hicimos la semana pasada. Donde se le indicaba una velocidad para cada una de las ruedas y este se encargaba de cumplir dicha velocidad incluso si perturbaciones la modificaban. Dicho modelo se ha agrupado en el subsistema *"PieroControladoV"*.

Como este subsistema está preparado para las velocidades de cada rueda, para adaptarle la velocidad lineal y angular requerida debemos usar el modelo cinemático inverso.

![Modelo Cinemático](https://github.com/user-attachments/assets/afd2539f-bc77-4695-9b8f-194fa043317e)

Para ello sabiendo que las velocidades son las que se muestran en el siguiente croquis:

![Croquis Velocidades](https://github.com/user-attachments/assets/75d05878-a5d4-4687-8b67-6a3c5da980af)


La matriz del modelo cinemático inverso dependería de la distancia entre las ruedas. De forma que podríamos hacer el subsistema *MCI*:

![MCI](https://github.com/user-attachments/assets/6c10a0ab-36d1-4ac5-8ec0-bc75b431777b)


Una vez que hemos calculado las velocidades de cada rueda correspondientes, y ya se ha controlado el robot, para poder monitorizar el funcionamiento se necesita volver a convertir las velocidades de las ruedas a velocidad angular y lineal. Para ello debemos usar el modelo cinemático directo. Que se correspondería con el subsistema *MCD*:

![MCD](https://github.com/user-attachments/assets/d2095352-4431-4c65-a757-40b8510f300d)


Evidentemente, este también depende de la distancia entre las ruedas. De forma que todo el control quedaría:

![Control y modelo cinemático](https://github.com/user-attachments/assets/c4fbf528-26b0-453d-a838-026c8253e80b)



## Odometría
Para poder entender mejor el funcionamiento del robot lo ideal sería convertir esas velocidades a su respectiva posición y orientación. Para ello crearemos otro subsistema que convierta la velocidad lineal y angular en las correspondientes coordenadas x, y, más su orientación o. Esta predicción de la posición del robot se le llama odometría y la podemos calcular con elsiguiente subsistema:

![Odometría](https://github.com/user-attachments/assets/c3f9deee-fa29-49e0-a0b8-53511dcc2aec)

Con todo obtendríamos el modelo *ControlVehiculoV*, en mi caso usando una d = 0.22:

![ControlVehiculoV](https://github.com/user-attachments/assets/d06dc8ec-d2a3-4f1e-9ace-8bb23ed36e93)


Donde tal y como queríamos, indicándole una velocidad lineal y angular controla al robot, y además podemos visualizar la posición que se supone que tiene en el mapa, para así monitorizar las trayectorias que está realizando.

https://github.com/user-attachments/assets/85f0c6db-6380-4e9e-8658-d2c4580f40c3



# Trayectorias
Una vez que ya podemos controlar al robot cómodamente, el siguiente paso es indicarle una trayectoria para que la siga. Lo único que tenemos que hacer es modificar la entrada constante por otra que cambie en el tiempo en función de la acción que debe hacer el robot.

## Signal Editor
Hay varias formas de construir la trayectoria. La más "bruta" es construir a mano la señal correspondiente para que la vaya siguiendo. En nuestro caso el objetivo va a ser salir de mi habitación. Para ello, primero mido las distancias. Sabiendo la velocidad a la que se moverá, calculo el tiempo que deberá estar haciendo cada acción y con ello construyo una señal para la velocidad lineal y otra para la velocidad angular.

![Trayectoria Signal Editor](https://github.com/user-attachments/assets/e2d53f9b-07ce-4f0c-be85-00729666f132)

Como se puede apreciar, cuando gira se reduce la velocidad lineal para facilitar el giro. Dependiendo de si gira hacia la derecha o hacia la izquierda la velocidad será negativa o positiva respectivamente. Este funcionamiento se puede verificar en el vídeo al final.


## Stateflow
El problema de construir la señal a mano es que es muy poco intuitivo y cualquier modificación es muy laboriosa. Por eso son mejores alternativas como hacer un diagrama de estados. Como aprendimos en el curso [Stateflow Onramp](https://github.com/andresgarp/PIERO/wiki/Stateflow-Onramp-y-Control-en-Bucle-Cerrado#curso-stateflow-onramp), hemos creado una maquina de estados donde se le proporciona como entrada las coordenadas *x* e *y* y la orientación *o*, y proporciona como salida las velocidades *v* y *w*.

![Trayectoria Diagrama de Estados](https://github.com/user-attachments/assets/9e4cf60b-bcce-4d42-aa33-ca7273c83b7a)

En este caso es más intuitivo hacer la trayectoria, ya que no hay que calcular el tiempo. Simplemente indicando lo que queremos que avance sería suficiente. Además es mucho más fácil corregir algún error en caso de medir mal o que no funcione de la forma esperada. Para tener aún más flexibilidad, para indicar la velocidad de avance y giro he usado tres parámetros (mov_v, turn_v, turn_w), de forma que podría cambiar todas las velocidades simultáneamente.

## Vídeo
Ambas formas de generar la trayectoria funcionan igual. Evidentemente es mucho más práctica la segunda y por ello será la que se use de ahora en adelante para la lógica del robot. Para comprobar el funcionamiento se puede observar al robot saliendo exitosamente de la habitación.

https://github.com/user-attachments/assets/3c47143d-71c4-4db7-96cd-5cc83fd29a92


En este caso el vídeo se corresponde a la señal del Signal Editor, con el Stateflow sería:

https://github.com/user-attachments/assets/4462fed6-80d8-4e72-8473-fe6309f521aa



