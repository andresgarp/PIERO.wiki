Esta semana hemos completado el curso de Simulink **"Stateflow Onramp"**, el cual se exige realizar en la asignatura. Por otra parte, también hemos modelado un controlador en bucle cerrado y un modelo virtual que replica el comportamiento ante una entrada escalón de nuestro PIERO.

### ÍNDICE
1. [Curso Stateflow Onramp](https://github.com/Escuela-de-Ingenierias-Industriales/Seguimiento_Individual-010000010100011101010000/wiki/Stateflow-Onramp-y-Control-en-Bucle-Cerrado#curso-stateflow-onramp)
2. [Control en Bucle Cerrado](https://github.com/Escuela-de-Ingenierias-Industriales/Seguimiento_Individual-010000010100011101010000/wiki/Stateflow-Onramp-y-Control-en-Bucle-Cerrado#control-en-bucle-cerrado)
   - [Modelo del Piero](https://github.com/Escuela-de-Ingenierias-Industriales/Seguimiento_Individual-010000010100011101010000/wiki/Stateflow-Onramp-y-Control-en-Bucle-Cerrado#modelo-del-piero)
   - [Controlador en Bucle Cerrado](https://github.com/Escuela-de-Ingenierias-Industriales/Seguimiento_Individual-010000010100011101010000/wiki/Stateflow-Onramp-y-Control-en-Bucle-Cerrado#controlador-en-bucle-cerrado)

# Curso Stateflow Onramp
En el curso de Simulink **Stateflow Onramp**, aprendimos a modelar sistemas basados en lógica de estados y eventos, utilizando diagramas de estado como herramienta principal. Descubrimos cómo representar diferentes modos de un sistema mediante estados, conectarlos a través de transiciones condicionadas y definir acciones específicas que se ejecutan dentro de cada estado o durante los cambios entre ellos.  

Trabajamos con temporizadores para modelar comportamientos dependientes del tiempo y entendimos cómo manejar eventos que desencadenan transiciones, lo que resulta clave para sistemas de control dinámicos. También aprendimos a integrar datos entre Stateflow y Simulink, utilizando variables locales, de entrada y salida, para lograr una interacción fluida entre ambos entornos.  

En cuanto a los ejercicios, modelamos sistemas como un semáforo, donde representamos estados como "verde", "amarillo" y "rojo", con transiciones basadas en temporizadores y lógica condicional. El ejercicio final fue programar un robot móvil "aspiradora", el cual inevitablemente nos recuerda al PIERO. Así que es innegable la utilidad de dicho curso para programar en Simulink nuestro robot.

El diploma en cuestión que acredita mi finalización del curso:

![Diplama de Certificación de Curso Stateflow Onramp completado](https://github.com/user-attachments/assets/0d185dba-f349-447b-9eb0-c750911b1c5b)

# Control en Bucle Cerrado
Para poder tener un control más preciso, que de forma inteligente modifique la entrada para obtener siempre la velocidad deseada debemos tener una retroalimentación. Para así saber el error entre la velocidad actual y la deseada y poder corregirlo.

Por otra parte, hasta ahora siempre que queríamos comprobar el funcionamiento de nuestros modelos teníamos que probarlo en el PIERO. Pero para poder diseñar el control en bucle cerrado según unos parámetros específicos, debemos tener un modelo virtual para que Simulink pueda simular y ajustar el comportamiento del sistema sin necesidad de realizar pruebas físicas constantes.

## Modelo del Piero
Para hacer un modelo virtual del Piero, tenemos que calcular una función de transferencia para cada una de las ruedas. Para ello es necesario, previamente, observar la respuesta de estas ante una entrada escalón. Es por eso que usando de base el modelo [Rampa Motores](https://github.com/Escuela-de-Ingenierias-Industriales/Seguimiento_Individual-010000010100011101010000/wiki/Control-en-Bucle-Abierto#rampa-motores) que usamos para el control en bucle abierto, se cambia la señal a un pulso.

![Señal Pulso](https://github.com/user-attachments/assets/db1f7d89-5aa3-4449-9f4e-644216664a70)

Con ello obtenemos y guardamos la respuesta de ambos motores.

![Respuesta ambos motores](https://github.com/user-attachments/assets/52fb5600-ddec-419f-b0af-1fe2d351b5bb)

Usando el "System Identification" de Simulink calculamos diferentes funciones de transferencia, y comparando la respuesta de estas junto a la del robot en ambos casos finalmente nos quedamos con la de dos polos y ningún cero. Ya que al ser todas muy similares hemos priorizado evitar tener un cero.

![Comparación de las funciones de transferencia con la respuesta](https://github.com/user-attachments/assets/fb9e1af1-ac33-4cf3-a17b-10bdfe4b478a)
![Comparación derecha](https://github.com/user-attachments/assets/6c088c73-6d94-48cb-9c7f-7d25a5b0ed5f)



Finalmente, con las dos funciones de transferencia se ha hecho el subsistema **PieroModel**:

![PieroModel](https://github.com/user-attachments/assets/1b2e9231-743d-4076-85b7-7763ae79153e)

Para dependiendo de si se simula o si se sube a la placa use un modelo u otro hemos hecho otro subsistema, al que hemos llamado directamente **Piero** donde hemos unido ambos. El bloque *Variant Source*, dependiendo de si es una simulación o generación de código tomará el subsistema correspondiente.

![Piero Subsystem](https://github.com/user-attachments/assets/314c9a33-5f07-4f2f-95ae-dd07af555b29)

## Controlador en Bucle Cerrado
Para controlar el sistema en BC, se ha diseñado un subsistema donde se aplica un PID para cada uno de los motores.

![ControlerBC](https://github.com/user-attachments/assets/4d0a9a75-1737-4dcb-bb6e-0505dd3afd5b)

Para calcular cada PID hemos usado el *PID tuner* donde manualmente se puede ir ajustando la respuesta para que responda de la forma deseada.

![{B3048EF2-A452-4130-84A2-7112DB82E7D9}](https://github.com/user-attachments/assets/f5dd263b-446b-4d83-9b10-9063061d7989)
![{93D4CC2B-1382-4681-8E3C-37D7FB7E4673}](https://github.com/user-attachments/assets/83a8fc71-7629-4f03-a57f-4c74eec9456c)

Pero como habíamos comentado antes, para ello Simulink saber que sistema está tratando, por eso lo hemos calculado directamente desde el modelo **ControlBC**:

![ControlBC](https://github.com/user-attachments/assets/aba61f5a-f1f3-4adb-9671-cb34434786d2)

Lo más importante para el funcionamiento óptimo, es que ambos motores tengan la misma respuesta, para que así vayan lo más parejos posible. Por eso hemos diseñado ambos para que tengan exactamente un tiempo de subida (Rise time) de 0.5 segundos y un tiempo de establecimiento (Setting time) de 0.89 segundos.

https://github.com/user-attachments/assets/8ebec0d5-9e81-48d0-90a5-966c520589b8


