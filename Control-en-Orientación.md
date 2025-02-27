El siguiente punto es quitarnos las velocidades como entradas, para que únicamente le indiquemos al robot donde queremos que vaya. El primer paso es un control en bucle cerrado de la orientación. Donde indicándole la orientación deseada el PIERO ajuste la velocidad angular necesaria para obtenerla de forma suave.

### ÍNDICE
1. [Controlador de Orientación](https://github.com/Escuela-de-Ingenierias-Industriales/Seguimiento_Individual-010000010100011101010000/wiki/Control-en-Orientaci%C3%B3n#controlador-de-orientaci%C3%B3n) 


# Controlador de Orientación
Para tener un control más preciso es necesario tener información de la orientación del robot. Para ello necesitamos un control en bucle cerrado donde se reste la orientación actual a la deseada, para así saber la que nos falta. Pero la diferencia en radianes no es una entrada para la velocidad angular. Por eso debemos implementar un controlador que actúe sobre este error y lo adapte.

Para ello como bien sabemos existen tres componentes: proporcional, derivativa e integral. Como este es un segundo controlador (el primero está en el control de las ruedas), nos interesa que sea lo más simple posible. De forma que probamos primero con un proporcional, y afortunadamente con este es suficiente para satisfacer nuestras necesidades.

Nuestro controlador en cuestión sería el siguiente:

![Controlador P](https://github.com/user-attachments/assets/2a41f3b5-3b72-4317-ba95-363ce4817169)


Con ese cambio ya tendríamos todo lo necesario para nuestro control en orientación

![TrayectoriaOrientacion](https://github.com/user-attachments/assets/a0e316be-e40a-431f-b30a-855b4e448623)


Este modelo seguirá la misma trayectoria que los anteriores controlando la orientación. Por tanto, únicamente hemos tenido que adaptar la trayectoria para que la salida en vez de la velocidad angular sea la orientación correspondiente.

![TrayectoriaModificada](https://github.com/user-attachments/assets/d4903386-34af-4eca-baa5-1ec8587a39dd)


https://github.com/user-attachments/assets/2321add6-9dae-4116-b7d1-33bf85d05839




