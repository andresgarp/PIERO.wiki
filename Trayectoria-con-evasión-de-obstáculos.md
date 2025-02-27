Una vez diseñado el control en orientación, únicamente queda indicarle la trayectoria mediante los puntos donde queremos que vaya y sea el programa el que automáticamente calcule las velocidades pertinentes para llegar. Además también nos interesa integrar los sensores para que en caso de detectar un obstáculo lo esquive.

### ÍNDICE
1. [Pure Pursuit](https://github.com/Escuela-de-Ingenierias-Industriales/Seguimiento_Individual-010000010100011101010000/wiki/Trayectoria-con-evasi%C3%B3n-de-obst%C3%A1culos#pure-pursuit)
2. [Evitar Obstáculos](https://github.com/Escuela-de-Ingenierias-Industriales/Seguimiento_Individual-010000010100011101010000/wiki/Trayectoria-con-evasi%C3%B3n-de-obst%C3%A1culos#evitar-obst%C3%A1culos)
   * [Vídeo](https://github.com/Escuela-de-Ingenierias-Industriales/Seguimiento_Individual-010000010100011101010000/wiki/Trayectoria-con-evasi%C3%B3n-de-obst%C3%A1culos#v%C3%ADdeo)

# Pure Pursuit
Como hemos comentado, nos interesa proporcionarle al robot unos puntos que indiquen la trayectoria que debe seguir, y que el por propia cuenta calcule las velocidades necesarias para ir a esos puntos. Para ello hay variedad de formas de hacerlo, nosotros vamos a hacerlo usando un script de Matlab.

A este se le indicará como parámetros de entrada los puntos deseados *"waypoints"* y la posición actual *"pose"*, la salida serán la velocidad y orientación pertinente. Además, como la trayectoria puede ir definida por más de un punto, será necesario llevar un contador interno para saber cual es el siguiente. Por tanto, una entrada y salida se conectarán para proporcionar esta información.

El modelo de **TrayectoriaPurePursuit** usando esta función y todo lo que usábamos en el control de orientación sería:

![TrayectoriaPurePursuit](https://github.com/user-attachments/assets/96768a9e-ab29-4cd7-8d95-cfaf33a28861)

Esta función internamente es muy sencilla. Únicamente calcula la orientación necesaria y controla si ya hemos llegado al punto para pasar al siguiente. Para evitar tener que pasar por el punto exacto usamos un margen ``LA``.

```
function [v, o, i1] = PurePursuit(pose, waypoints, i)

% Margen de distancia
LA = 0.20;

%Inicializamos variables
v = 0.205;
o = 0;
if(isempty(i) || i < 1)
    i = 1;
end

% Extraemos la posición
x = pose(1);
y = pose(2);

if(length(waypoints) >= i)
    distancia = sqrt((waypoints(i,1)-x)^2 + (waypoints(i,2)-y)^2);

    if(distancia > LA)
        o = atan2(waypoints(i,2)-y, waypoints(i,1)-x);
        v = 0.205;
    else
        i = i+1;
    end    
else
    o = 0;
    v = 0;
end

i1 = i;
```

Con esta función y los *"waypoints"* ``[0 0; 0.9 0; 0.9 0.7; 3.7 0.6; 3.7 -2.4]`` obtenemos la siguiente trayectoria. Que como de costumbre, representa la ruta para salir de mi habitación que hemos estado usando hasta ahora.

![Trayectoria Waypoints](https://github.com/user-attachments/assets/cbc67f6c-2834-4b7b-9ca8-b2a3e8eb7b07)



# Evitar Obstáculos

Ya lo único que faltaría sería que el robot detecte si hay algún obstáculo a lo largo de la trayectoria y que lo sortee por su cuenta. Para ello vamos a implementar un flujo de estados que use la entrada de los sensores para ir alternando entre la trayectoria o el sorteo de obstáculos propiamente dicho. Esto lo conseguiremos mediante un switch y una señal de control, el cual en función de esta señal pasará al modelo cinemático la función adecuada.

El flujo en cuestión lo único que haría es comprobar la medida de los sensores. Si esta es inferior a un mínimo, se cambia la señal de control y se asigna una velocidad lineal y angular para girar al PIERO en dirección opuesta al obstáculo.

![Flujo Obstáculos](https://github.com/user-attachments/assets/391554a5-8353-49ce-b580-9a9815f183f3)

Pese a tener tres láseres y dos sónares, en esta primera versión únicamente se han usado los láseres, ya que estos dan menos problemas que los sónares. Pero la idea es usar las cinco medidas para obtener una evasión de obstáculos mejor. Además, también está la posibilidad de usar la información de la pose para la lógica de evitar obstáculos, aunque en este flujo no se haya usado.

El modelo **TrayectoriaObstaculos** donde se implementa todo lo anaterior junto al modelo del *"Pure Pursuit"* sería el siguiente:

![TrayectoriaObstáculos](https://github.com/user-attachments/assets/98145ac2-ee66-410f-a68a-22744e95bcc3)

Pese a no usarse la pose y las medidas de los sónares, para facilitar futuras implementaciones, ya se han dejado conectadas. Además, para poder entender mejor que está pensando el robot desde fuera, se han añadido los leds. Donde mediante un script se controlan en función de la señal de control, poniéndolos en verde si está siguiendo la trayectoria, o en rojo intermitente si ha visto un obstáculo y esta esquivándolo.

```
function leds = LedControl(control, sonares, laseres)
% Función para controlar los leds. Salida entero del 1-15
    % 1:  Azul
    % 2:  Verde
    % 3:  Cyan
    % 4:  Rojo
    % 5:  Rosa
    % 6:  Amarillo
    % 7:  Blanco
    % 8:  -----------------
    % 9:  Azul Intermitente
    % 10: Verde Intermitente
    % 11: Cyan Intermitente
    % 12: Rojo Intermitente
    % 13: Rosa Intermitente
    % 14: Amarillo Intermitente
    % 15: Blanco Intermitente

sonarIzq = sonares(1);
sonarDch = sonares(2);

laserIzq = laseres(1);
laserCto = laseres(2);
laserDch = laseres(3);
    
leds = 2;

if(control == 1)
    leds = 12;    
end
```

Al igual que antes, se ha dejado conectada también la entrada de los láseres y los sónares para facilitar futuras implementaciones donde se usen estas entradas para una lógica de control más compleja.

## Vídeo
Por último, para verificar el funcionamiento de todo este modelo está un vídeo con el robot siguiendo la trayectoria indicada, y esquivando los obstáculos que se le han puesto en medio. 


https://github.com/user-attachments/assets/52664c4a-1bd9-48c2-b022-daa0c7c057a9


