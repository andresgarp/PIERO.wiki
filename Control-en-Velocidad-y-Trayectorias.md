Durante esta semana el objetivo es dejar de indicar la velocidad de cada rueda por separado y únicamente indicarle la velocidad lineal y angular que queremos que tenga.

### ÍNDICE
1. [Control del Vehículo en Velocidad](https://github.com/Escuela-de-Ingenierias-Industriales/Seguimiento_Individual-010000010100011101010000/wiki/Control-en-Velocidad-y-Trayectorias#control-del-veh%C3%ADculo-en-velocidad)
   * [Modelo Cinemático](https://github.com/Escuela-de-Ingenierias-Industriales/Seguimiento_Individual-010000010100011101010000/wiki/Control-en-Velocidad-y-Trayectorias#modelo-cinem%C3%A1tico)
   * [Odometría](https://github.com/Escuela-de-Ingenierias-Industriales/Seguimiento_Individual-010000010100011101010000/wiki/Control-en-Velocidad-y-Trayectorias#odometr%C3%ADa)
2. [Trayectorias](https://github.com/Escuela-de-Ingenierias-Industriales/Seguimiento_Individual-010000010100011101010000/wiki/Control-en-Velocidad-y-Trayectorias#trayectorias)
   * [Signal Editor](https://github.com/Escuela-de-Ingenierias-Industriales/Seguimiento_Individual-010000010100011101010000/wiki/Control-en-Velocidad-y-Trayectorias#signal-editor)
   * [Stateflow](https://github.com/Escuela-de-Ingenierias-Industriales/Seguimiento_Individual-010000010100011101010000/wiki/Control-en-Velocidad-y-Trayectorias#stateflow)
   * [Vídeo](https://github.com/Escuela-de-Ingenierias-Industriales/Seguimiento_Individual-010000010100011101010000/wiki/Control-en-Velocidad-y-Trayectorias#v%C3%ADdeo)


# Control del Vehículo en Velocidad
## Modelo Cinemático
La base del control por velocidad es el [control en bucle cerrado](https://github.com/Escuela-de-Ingenierias-Industriales/Seguimiento_Individual-010000010100011101010000/wiki/Stateflow-Onramp-y-Control-en-Bucle-Cerrado#control-en-bucle-cerrado) que hicimos la semana pasada. Donde se le indicaba una velocidad para cada una de las ruedas y este se encargaba de cumplir dicha velocidad incluso si perturbaciones la modificaban. Dicho modelo se ha agrupado en el subsistema *"PieroControladoV"*.

Como este subsistema está preparado para las velocidades de cada rueda, para adaptarle la velocidad lineal y angular requerida debemos usar el modelo cinemático inverso.

![Modelo Cinemático](https://github.com/user-attachments/assets/a5b3160e-f794-4a6b-bdd8-11ba96987bbb)

Para ello sabiendo que las velocidades son las que se muestran en el siguiente croquis:

![Croquis Velocidades](https://github.com/user-attachments/assets/55b456d6-e8f0-4668-aa9e-7a92b631c425)

La matriz del modelo cinemático inverso dependería de la distancia entre las ruedas. De forma que podríamos hacer el subsistema *MCI*:

![MCI](https://github.com/user-attachments/assets/47219868-cb8e-4715-a8da-59a4ffb2e35d)


Una vez que hemos calculado las velocidades de cada rueda correspondientes, y ya se ha controlado el robot, para poder monitorizar el funcionamiento se necesita volver a convertir las velocidades de las ruedas a velocidad angular y lineal. Para ello debemos usar el modelo cinemático directo. Que se correspondería con el subsistema *MCD*:

![MCD](https://github.com/user-attachments/assets/8c43c853-beef-46cf-ac56-cb32b8fba175)

Evidentemente, este también depende de la distancia entre las ruedas. De forma que todo el control quedaría:

![Control y modelo cinemático](https://github.com/user-attachments/assets/e53fb32c-a7a2-4233-9ad7-81e7d728a4c7)


## Odometría
Para poder entender mejor el funcionamiento del robot lo ideal sería convertir esas velocidades a su respectiva posición y orientación. Para ello crearemos otro subsistema que convierta la velocidad lineal y angular en las correspondientes coordenadas x, y, más su orientación o. Esta predicción de la posición del robot se le llama odometría y la podemos calcular con elsiguiente subsistema:

![Odometría](https://github.com/user-attachments/assets/468b645a-744f-4e1e-a6da-3fc5e128cc9d)

Con todo obtendríamos el modelo *ControlVehiculoV*, en mi caso usando una d = 0.22:

![ControlVehiculoV](https://github.com/user-attachments/assets/959a9c14-bbd6-4184-8162-af0c30ffc18c)

Donde tal y como queríamos, indicándole una velocidad lineal y angular controla al robot, y además podemos visualizar la posición que se supone que tiene en el mapa, para así monitorizar las trayectorias que está realizando.


https://github.com/user-attachments/assets/279662f7-ffb6-456d-9a54-f80a3f132a1f



# Trayectorias
Una vez que ya podemos controlar al robot cómodamente, el siguiente paso es indicarle una trayectoria para que la siga. Lo único que tenemos que hacer es modificar la entrada constante por otra que cambie en el tiempo en función de la acción que debe hacer el robot.

## Signal Editor
Hay varias formas de construir la trayectoria. La más "bruta" es construir a mano la señal correspondiente para que la vaya siguiendo. En nuestro caso el objetivo va a ser salir de mi habitación. Para ello, primero mido las distancias. Sabiendo la velocidad a la que se moverá, calculo el tiempo que deberá estar haciendo cada acción y con ello construyo una señal para la velocidad lineal y otra para la velocidad angular.

![Trayectoria Signal Editor](https://github.com/user-attachments/assets/5050a2fa-f530-4886-b45a-89147f580278)

Como se puede apreciar, cuando gira se reduce la velocidad lineal para facilitar el giro. Dependiendo de si gira hacia la derecha o hacia la izquierda la velocidad será negativa o positiva respectivamente. Este funcionamiento se puede verificar en el vídeo al final.


## Stateflow
El problema de construir la señal a mano es que es muy poco intuitivo y cualquier modificación es muy laboriosa. Por eso son mejores alternativas como hacer un diagrama de estados. Como aprendimos en el curso [Stateflow Onramp](https://github.com/Escuela-de-Ingenierias-Industriales/Seguimiento_Individual-010000010100011101010000/wiki/Stateflow-Onramp-y-Control-en-Bucle-Cerrado#curso-stateflow-onramp), hemos creado una maquina de estados donde se le proporciona como entrada las coordenadas *x* e *y* y la orientación *o*, y proporciona como salida las velocidades *v* y *w*.

![Trayectoria Diagrama de Estados](https://github.com/user-attachments/assets/5eb6d24f-57c3-4cfa-af71-ade1cd2af87b)

En este caso es más intuitivo hacer la trayectoria, ya que no hay que calcular el tiempo. Simplemente indicando lo que queremos que avance sería suficiente. Además es mucho más fácil corregir algún error en caso de medir mal o que no funcione de la forma esperada. Para tener aún más flexibilidad, para indicar la velocidad de avance y giro he usado tres parámetros (mov_v, turn_v, turn_w), de forma que podría cambiar todas las velocidades simultáneamente.

## Vídeo
Ambas formas de generar la trayectoria funcionan igual. Evidentemente es mucho más práctica la segunda y por ello será la que se use de ahora en adelante para la lógica del robot. Para comprobar el funcionamiento se puede observar al robot saliendo exitosamente de la habitación.

https://github.com/user-attachments/assets/1ca879ce-e438-44a2-863d-ff6b3eb02fa1

En este caso el vídeo se corresponde a la señal del Signal Editor, con el Stateflow sería:

https://github.com/user-attachments/assets/507d0296-6fd7-4c05-9a05-32534fa9d753



