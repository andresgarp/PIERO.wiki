Se nos pedía un vídeo donde se observara al robot evitando las paredes donde también se visualizaran los leds cambiando de color en función de los sensores. Además está semana se mejoro el primer diseño del robot (1.0) dando luz a una nueva versión (1.1).

### ÍNDICE
1. [Evita Paredes](https://github.com/andresgarp/PIERO/wiki/Evitar-paredes-y-PIERO-1.1#evita-paredes)
   1. [Calibración de los Sensores](https://github.com/andresgarp/PIERO/wiki/Evitar-paredes-y-PIERO-1.1#calibraci%C3%B3n-de-los-sensores)
   2. [Vídeo evitando paredes](https://github.com/andresgarp/PIERO/wiki/Evitar-paredes-y-PIERO-1.1#v%C3%ADdeo-evitando-paredes)
2. [PIERO 1.1](https://github.com/andresgarp/PIERO/wiki/Evitar-paredes-y-PIERO-1.1#piero-11)

# Evita Paredes
Como hemos comentado, en la tarea se pide subir un vídeo donde se vea el funcionamiento del PIERO. Más exactamente:
1. Piero moviéndose en línea recta con poca desviación en 3 metros
2. Piero cambiando de color en función de los sensores
3. Calibración de sensores, con varias medidas y su valor
4. Piero evitando paredes (en un rincón y cerca de la puerta)

Para ello se tomará de base el modelo diseñado en ["Primeros Controladores"](https://github.com/andresgarp/PIERO/wiki/Primeros-Controladores-y-Dise%C3%B1o-del-Chasis#controladores). Donde se han modificado los correspondientes subsistemas para que se adapten a nuestro robot.

<img src="https://github.com/user-attachments/assets/08e88c18-61ed-4a85-870f-4fc9c997f3ee" width="800">

.

Se han puesto nuestros pines correspondientes según indicamos en ["Conexión Sensores y Actuadores"](https://github.com/Escuela-de-Ingenierias-Industriales/Seguimiento_Individual-010000010100011101010000/wiki/Montaje-del-PIERO#conexi%C3%B3n-sensores-y-actuadores), quedando los subsistemas de la siguiente forma:

### Sensores
<img src="https://github.com/user-attachments/assets/30ca933d-6fcd-466e-9437-610811a7fe23" width="600">

### Motores
<img src="https://github.com/user-attachments/assets/69658545-d55a-44e9-b4ea-bb60743a42cb" width="700">

Como se explico en páginas anteriores, los pines Enable, tanto A como B, se mantienen con el "jumper" puesto, por tanto están siempre encendidos. Y tanto la velocidad como la orientación de los motores se controlan mediante los cuatro pines IN1, IN2, IN3 y IN4.

### Leds
<img src="https://github.com/user-attachments/assets/37fb14e6-7d03-4b74-bf97-2d4e5569fcb7" width="700">

En nuestro caso se han usado dos Leds, por tanto, como ahora mismo queremos que ambos estén encendidos del mismo color las dos salidas de cada color se conectan a la lógica correspondiente.

### Señalización Luces
El código de colores que se ha seguido para esta tarea es el mismo que se uso tiempo atrás:
- Verde: no obstáculo
- Azul: obstáculo derecha
- Roja: obstáculo izquierdo
- Roja parpadeante: obstáculo a ambos lados

El control se ha modificado por uno mediante puertas lógicas mejor.

<img src="https://github.com/user-attachments/assets/5b78c11f-bd6d-4191-b0e8-4e622464fb70" width="700">


### Controlador Motores

Por último el controlador de los motores se ha dejado prácticamente igual, únicamente añadiendo una saturación para evitar cambios muy bruscos cuando los sensores miden distancias muy grandes. Aún así, al ser un control tan directo recurrentemente el robot tiene acelerones.

<img src="https://github.com/user-attachments/assets/ba945a55-0d2d-47cc-ad4a-d90ba5d1df80" width="700">

## Calibración de los Sensores
Para calibrar los sensores hemos usado un metro y un obstáculo (más grande para las medidas lejanas, y más pequeño para las cercanas). Este lo poníamos a una distancia conocida de forma perpendicular al sensor, y veíamos la salida que nos proporcionaba.

![Calibrando Sensores](https://github.com/user-attachments/assets/15d05c0d-8fbc-4c7a-8c10-650b17810548)

Fuimos anotando las diferentes medidas para los tres láseres.

| **Distancia (cm)** | **Izquierda** | **Centro** | **Derecha**|
|--------------------|---------------|------------|------------|
| **100** |  | 100-107 | 100-103 | 
| **90** |  | 92-97 | 92-93 |
| **80** |  | 83-86 | 83-84 |
| **70** |  | 74-76 | 74-75|
| **60** | 63 | 64-66 | 64-65 |
| **50** | 53 | 54-56 | 55 |
| **40** | 43 | 45 | 45 |
| **30** | 32-33 | 35 | 34-35 |
| **20** | 22 | 25 | 24.5 |

Parece bastante evidente que el de la derecha y el del centro miden sobre 5cm más, mientras el de la izquierda mide 3cm más. Sobre 110cm ya empiezan a no detectar los objetos.

Por otra parte, los sónares:

| **Distancia (cm)** | **Izquierda** | **Derecha**|
|--------------------|---------------|------------|
| **20** | 19-19.3 |   | 
| **30** | 29.5 | 29 |
| **40** | 38.5 | 38.5 |
| **50** | 48 | 48|
| **60** | 58 | 58 |
| **70** | 68.5 | 68.5 |
| **80** | 78 | 79.5 |
| **100** | 99 |   |
| **125** | 125 |   |
| **150** | 148|   |
| **200** | 197 |   |
| **250** | 243 |   |

En este caso los dos son muy similares, con un desvío aproximado de -2cm.

## Vídeo Evitando Paredes
Con todo esto finalmente nuestro PIERO puede detectar y evitar los obstáculos y las paredes.

https://github.com/user-attachments/assets/64b096b1-885b-4883-9d55-ba6fa2227d4c


Como se puede observar en el vídeo inicialmente recorre unos metros sin desviarse prácticamente nada y cuando se arrincona logra salir sin problemas. Al final del vídeo también podemos ver como esquiva la pata de la mesa sin dificultad. En este vídeo al estar todas las paredes cerca no se puede apreciar fácilmente la señalización de las luces.

https://github.com/user-attachments/assets/da78ba9d-c92b-40d6-b7d3-67b904eccf76


# PIERO 1.1
En el primer diseño, los sensores sonar US-016 se encontraban tan juntos que generaban entre ellos interferencias, haciendo que las medidas que recibían no fuesen estables. Por tanto, para mejorar este problema junto a otros problemas menores se rediseño el chasis. Además, para añadir robustez, al ver que  los láseres son más estables que los sonar se han añadido dos más a los laterales para así tener una red de sensores más completa.

Este nuevo diseño se ha hecho añadiendo las modificaciones al diseño anterior, y volviendo a imprimir. Por tanto, al ser un proceso idéntico al que se puede encontrar en [Diseño del Chasis](https://github.com/andresgarp/PIERO/wiki/Primeros-Controladores-y-Dise%C3%B1o-del-Chasis#chasis-del-piero), [Impresión del Chasis](https://github.com/andresgarp/PIERO/wiki/Impresi%C3%B3n-del-Chasis-y-primer-Branch#impresi%C3%B3n-del-chasis) y [Montaje del PIERO](https://github.com/andresgarp/PIERO/wiki/Montaje-del-PIERO), no se volverá a detallar todos estos aspectos individualmente. Únicamente enumeraremos las diferencias de esta segunda versión respecto a la primera:

### Cambios de diseño
- Separar los US-016 respecto al centro
- Añadir dos sensores láser VL53L0X a los laterales
- Añadir el conversor DC-DC

### Corrección de errores
- Bajar la rueda loca para que esté a ras de la superficie
  > En la versión anterior se planificó para que la rueda loca estuviese un poco introducida dentro del chasis. Pero el robot quedaba muy inclinado y se tuvo que imprimir una pieza para nivelarla. Para evitar usar piezas adicionales se corrige este error.

- Bajar el sensor de batería del lateral de las baterías a la base
  > Era muy incómodo de manipular ya que el destornillador no se podía introducir.

- Ampliar el hueco del L298N para evitar limar
  > Error de medida o con las tolerancias 

- Agrandar los agujeros para los láseres
  > En el diseño anterior el agujero para los láseres era rectangular, y al ponerlos la señal interfería. Para despejar el camino del haz láser se ha abierto el agujero con un ángulo de 45º.

Si vemos el modelo desde Solidworks de este nuevo diseño sería:


![Modelo desde arriba](https://github.com/user-attachments/assets/b48ab413-c7a1-4167-bd1b-00eabacf4a26)

![Modelo desde enfrente](https://github.com/user-attachments/assets/8ffce3b1-9592-40e7-872a-3bcba8dd79da)

Y una vez montado, a falta de añadir los láseres:

![Piero 1.1 Montado](https://github.com/user-attachments/assets/68fa6f2e-37c9-4ce1-bea9-46db8ede4964)
