El siguiente punto es quitarnos las velocidades como entradas, para que únicamente le indiquemos al robot donde queremos que vaya. El primer paso es un control en bucle cerrado de la orientación. Donde indicándole la orientación deseada el PIERO ajuste la velocidad angular necesaria para obtenerla de forma suave.

### ÍNDICE
1. [Controlador de Orientación](https://github.com/andresgarp/PIERO/wiki/Control-en-Orientaci%C3%B3n#controlador-de-orientaci%C3%B3n) 


# Controlador de Orientación
Para tener un control más preciso es necesario tener información de la orientación del robot. Para ello necesitamos un control en bucle cerrado donde se reste la orientación actual a la deseada, para así saber la que nos falta. Pero la diferencia en radianes no es una entrada para la velocidad angular. Por eso debemos implementar un controlador que actúe sobre este error y lo adapte.

Para ello como bien sabemos existen tres componentes: proporcional, derivativa e integral. Como este es un segundo controlador (el primero está en el control de las ruedas), nos interesa que sea lo más simple posible. De forma que probamos primero con un proporcional, y afortunadamente con este es suficiente para satisfacer nuestras necesidades.

Nuestro controlador en cuestión sería el siguiente:

![Controlador P](https://github.com/user-attachments/assets/0a9969fa-187e-4c8f-a26f-d9fb1d7d20d8)


Con ese cambio ya tendríamos todo lo necesario para nuestro control en orientación

![TrayectoriaOrientacion](https://github.com/user-attachments/assets/25852442-cb43-447d-a975-5c51994f021f)


Este modelo seguirá la misma trayectoria que los anteriores controlando la orientación. Por tanto, únicamente hemos tenido que adaptar la trayectoria para que la salida en vez de la velocidad angular sea la orientación correspondiente.

![TrayectoriaModificada](https://github.com/user-attachments/assets/c9e3dba4-c9ba-4b3d-95d3-3c995021b5ab)

https://github.com/user-attachments/assets/244c4470-25e4-4b93-8a6e-eaff12d810a5
