Esta semana hemos completado el curso de Simulink **"Stateflow Onramp"**, el cual se exige realizar en la asignatura. Por otra parte, también hemos modelado un controlador en bucle cerrado y un modelo virtual que replica el comportamiento ante una entrada escalón de nuestro PIERO.

### ÍNDICE
1. [Curso Stateflow Onramp](https://github.com/andresgarp/PIERO/wiki/Stateflow-Onramp-y-Control-en-Bucle-Cerrado#curso-stateflow-onramp)
2. [Control en Bucle Cerrado](https://github.com/andresgarp/PIERO/wiki/Stateflow-Onramp-y-Control-en-Bucle-Cerrado#control-en-bucle-cerrado)
   - [Modelo del Piero](https://github.com/andresgarp/PIERO/wiki/Stateflow-Onramp-y-Control-en-Bucle-Cerrado#modelo-del-piero)
   - [Controlador en Bucle Cerrado](https://github.com/andresgarp/PIERO/wiki/Stateflow-Onramp-y-Control-en-Bucle-Cerrado#controlador-en-bucle-cerrado)

# Curso Stateflow Onramp
En el curso de Simulink **Stateflow Onramp**, aprendimos a modelar sistemas basados en lógica de estados y eventos, utilizando diagramas de estado como herramienta principal. Descubrimos cómo representar diferentes modos de un sistema mediante estados, conectarlos a través de transiciones condicionadas y definir acciones específicas que se ejecutan dentro de cada estado o durante los cambios entre ellos.  

Trabajamos con temporizadores para modelar comportamientos dependientes del tiempo y entendimos cómo manejar eventos que desencadenan transiciones, lo que resulta clave para sistemas de control dinámicos. También aprendimos a integrar datos entre Stateflow y Simulink, utilizando variables locales, de entrada y salida, para lograr una interacción fluida entre ambos entornos.  

En cuanto a los ejercicios, modelamos sistemas como un semáforo, donde representamos estados como "verde", "amarillo" y "rojo", con transiciones basadas en temporizadores y lógica condicional. El ejercicio final fue programar un robot móvil "aspiradora", el cual inevitablemente nos recuerda al PIERO. Así que es innegable la utilidad de dicho curso para programar en Simulink nuestro robot.

El diploma en cuestión que acredita mi finalización del curso:

![Diploma de Certificación de Curso Stateflow Onramp completado](https://github.com/user-attachments/assets/f50477b9-982f-4e05-9ef9-496f40697c50)

# Control en Bucle Cerrado
Para poder tener un control más preciso, que de forma inteligente modifique la entrada para obtener siempre la velocidad deseada debemos tener una retroalimentación. Para así saber el error entre la velocidad actual y la deseada y poder corregirlo.

Por otra parte, hasta ahora siempre que queríamos comprobar el funcionamiento de nuestros modelos teníamos que probarlo en el PIERO. Pero para poder diseñar el control en bucle cerrado según unos parámetros específicos, debemos tener un modelo virtual para que Simulink pueda simular y ajustar el comportamiento del sistema sin necesidad de realizar pruebas físicas constantes.

## Modelo del Piero
Para hacer un modelo virtual del Piero, tenemos que calcular una función de transferencia para cada una de las ruedas. Para ello es necesario, previamente, observar la respuesta de estas ante una entrada escalón. Es por eso que usando de base el modelo [Rampa Motores](https://github.com/andresgarp/PIERO/wiki/Control-en-Bucle-Abierto#rampa-motores) que usamos para el control en bucle abierto, se cambia la señal a un pulso.

![Señal Pulso](https://github.com/user-attachments/assets/c89e4962-2fc3-4c78-9138-a9978de3f205)

Con ello obtenemos y guardamos la respuesta de ambos motores.

![Respuesta ambos motores](https://github.com/user-attachments/assets/cd07b50a-6cbf-42ff-ad29-63a1a4587649)

Usando el "System Identification" de Simulink calculamos diferentes funciones de transferencia, y comparando la respuesta de estas junto a la del robot en ambos casos finalmente nos quedamos con la de dos polos y ningún cero. Ya que al ser todas muy similares hemos priorizado evitar tener un cero.

![Comparación de las funciones de transferencia con la respuesta](https://github.com/user-attachments/assets/cea4aa2b-b9a3-4c57-a28f-bbf120cc2504)
![Comparación derecha](https://github.com/user-attachments/assets/bc9d3b3a-612f-4b29-a913-b4f3263e01ac)


Finalmente, con las dos funciones de transferencia se ha hecho el subsistema **PieroModel**:

![PieroModel](https://github.com/user-attachments/assets/823c2e82-9aa4-4756-89e2-f1ac0474b9cf)

Para dependiendo de si se simula o si se sube a la placa use un modelo u otro hemos hecho otro subsistema, al que hemos llamado directamente **Piero** donde hemos unido ambos. El bloque *Variant Source*, dependiendo de si es una simulación o generación de código tomará el subsistema correspondiente.

![Piero Subsystem](https://github.com/user-attachments/assets/fc54a8cd-ecb8-42b3-ae50-51619c5c2285)


## Controlador en Bucle Cerrado
Para controlar el sistema en BC, se ha diseñado un subsistema donde se aplica un PID para cada uno de los motores.

![ControlerBC](https://github.com/user-attachments/assets/e5ff83b1-af83-4124-b1d6-e244dcbdd3cb)

Para calcular cada PID hemos usado el *PID tuner* donde manualmente se puede ir ajustando la respuesta para que responda de la forma deseada.

![image](https://github.com/user-attachments/assets/9b017eea-4f21-486b-a12c-e522f3c88872)
![image](https://github.com/user-attachments/assets/3893f2e4-985f-4ab5-ae39-84eeb02f9bff)

Pero como habíamos comentado antes, para ello Simulink debe saber que sistema está tratando, por eso lo hemos calculado directamente desde el modelo **ControlBC**:

![ControlBC](https://github.com/user-attachments/assets/db92713a-97ca-4f33-86a9-eef9d86ed13a)

Lo más importante para el funcionamiento óptimo, es que ambos motores tengan la misma respuesta, para que así vayan lo más parejos posible. Por eso hemos diseñado ambos para que tengan exactamente un tiempo de subida (Rise time) de 0.5 segundos y un tiempo de establecimiento (Setting time) de 0.89 segundos.

https://github.com/user-attachments/assets/e9319964-6cd9-42c2-9e3c-47870de8bfa5