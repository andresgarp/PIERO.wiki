Esta semana se ha traído a la vida el diseño 3D del chasis que modelamos la semana pasada. Además se ha aprendido el funcionamiento de las ramificaciones de GitHub realizando el primer "*Branch*" en el repositorio grupal.

### ÍNDICE
1. [Impresión del Chasis](https://github.com/Escuela-de-Ingenierias-Industriales/Seguimiento_Individual-010000010100011101010000/wiki/Impresi%C3%B3n-del-Chasis-y-primer-Branch#impresi%C3%B3n-del-chasis)
2. [Primer Branch](https://github.com/Escuela-de-Ingenierias-Industriales/Seguimiento_Individual-010000010100011101010000/wiki/Impresi%C3%B3n-del-Chasis-y-primer-Branch#primer-branch)

# Impresión del Chasis
Con el modelo hecho en SolidWorks lo exportamos a `.stl` para abrirlo en nuestro slicer. En este caso hemos usado *Ultimaker Cura*, con el cual hemos obtenido el archivo `.gcode`.

![Captura de pantalla de Cura, donde está el chasis laminado indicando el número de capas, el peso, los metros de filamento y el tiempo de impresión](https://github.com/Escuela-de-Ingenierias-Industriales/Seguimiento_Individual-010000010100011101010000/blob/master/Imagenes/3_ChasisPIERO/Impresion/Chasis_1.0%20en%20Cura.jpg)

Durante las próximas horas estuvo imprimiéndose.

<img src="https://github.com/Escuela-de-Ingenierias-Industriales/Seguimiento_Individual-010000010100011101010000/blob/master/Imagenes/3_ChasisPIERO/Impresion/ChasisImprimiendo1.jpg" width="400">

<img src="https://github.com/Escuela-de-Ingenierias-Industriales/Seguimiento_Individual-010000010100011101010000/blob/master/Imagenes/3_ChasisPIERO/Impresion/ChasisImprimiendo2.jpg" width="400">

<img src="https://github.com/Escuela-de-Ingenierias-Industriales/Seguimiento_Individual-010000010100011101010000/blob/master/Imagenes/3_ChasisPIERO/Impresion/ChasisImprimiendo2.1.jpg" width="400">

<img src="https://github.com/Escuela-de-Ingenierias-Industriales/Seguimiento_Individual-010000010100011101010000/blob/master/Imagenes/3_ChasisPIERO/Impresion/ChasisImprimiendo3.jpg" width="400">

<img src="https://github.com/Escuela-de-Ingenierias-Industriales/Seguimiento_Individual-010000010100011101010000/blob/master/Imagenes/3_ChasisPIERO/Impresion/ChasisImprimiendo3.1.jpg" width="400">

<img src="https://github.com/Escuela-de-Ingenierias-Industriales/Seguimiento_Individual-010000010100011101010000/blob/master/Imagenes/3_ChasisPIERO/Impresion/ChasisImprimiendo4.jpg" width="400">

<img src="https://github.com/Escuela-de-Ingenierias-Industriales/Seguimiento_Individual-010000010100011101010000/blob/master/Imagenes/3_ChasisPIERO/Impresion/ChasisImprimiendo5.jpg" width="400">

---

Obteniendo finalmente el chasis con los soportes

<img src="https://github.com/Escuela-de-Ingenierias-Industriales/Seguimiento_Individual-010000010100011101010000/blob/master/Imagenes/3_ChasisPIERO/Impresion/ChasisBruto.jpg" width="500">

<img src="https://github.com/Escuela-de-Ingenierias-Industriales/Seguimiento_Individual-010000010100011101010000/blob/master/Imagenes/3_ChasisPIERO/Impresion/ChasisBrutoAbajo.jpg" width="500">

En cual toco realizar la limpieza de post-impresión pertinente hasta obtener el chasis que usaremos para nuestro robot.

<img src="https://github.com/Escuela-de-Ingenierias-Industriales/Seguimiento_Individual-010000010100011101010000/blob/master/Imagenes/3_ChasisPIERO/Impresion/ChasisLimpio.jpg" width="500">

<img src="https://github.com/Escuela-de-Ingenierias-Industriales/Seguimiento_Individual-010000010100011101010000/blob/master/Imagenes/3_ChasisPIERO/Impresion/ChasisLimpioAbajo.jpg" width="500">

Ahí será donde iremos anidando nuestros componentes en las siguientes semanas para montar el robot en su totalidad.

# Primer Branch
Para esta semana se nos pidió realizar el primer Branch en el repositorio grupal. Para ello cada uno creo un Branch con su nombre desde el mismo GitHub, y añadiendo el repositorio grupal a Matlab subimos cada unos su controlador para la señalización de las luces ahí. Siguiendo el código de colores:
- Verde: no obstáculo
- Azul: obstáculo derecha
- Roja: obstáculo izquierdo
- Roja parpadeante: obstáculo a ambos lados

Y eso mismo hemos modelado en Simulink
![Modelo de Señalización de las luces en Simulink](https://github.com/Escuela-de-Ingenierias-Industriales/Seguimiento_Individual-010000010100011101010000/blob/master/Imagenes/4_PrimerBranch/Subsistema%20de%20se%C3%B1alizacion.png)

Y luego al subirlo a nuestra ramificación ya tendríamos nuestro primer Branch

<img src="https://github.com/Escuela-de-Ingenierias-Industriales/Seguimiento_Individual-010000010100011101010000/blob/master/Imagenes/4_PrimerBranch/Branch%20en%20Matlab.png" width="600">

<img src="https://github.com/Escuela-de-Ingenierias-Industriales/Seguimiento_Individual-010000010100011101010000/blob/master/Imagenes/4_PrimerBranch/Branch%20en%20el%20GitHub%20grupal.png" width="1500">


