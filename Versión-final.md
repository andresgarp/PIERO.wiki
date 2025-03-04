Ya está prácticamente acabado. Como en la última impresión, al renovar el filamento se desnivelo la placa, el resultado no es del todo satisfactorio. Por eso, aprovechando que también vendrían bien cambiar un par de aspectos menores durante esta semana hemos vuelto a imprimirlo y montarlo.

### ÍNDICE
1. [Modelo definitivo](https://github.com/andresgarp/PIERO/wiki/Versi%C3%B3n-final#modelo-definitivo)
   * [Croquis del modelo](https://github.com/andresgarp/PIERO/wiki/Versi%C3%B3n-final#croquis-del-modelo)
2. [Impresión](https://github.com/andresgarp/PIERO/wiki/Versi%C3%B3n-final#impresi%C3%B3n)
3. [Montaje](https://github.com/andresgarp/PIERO/wiki/Versi%C3%B3n-final#montaje)

# Modelo definitivo

El modelo no ha variado mucho de la última impresión. Al no tener un cambio significativo que afecte al funcionamiento sigue siendo el PIERO 1.1. Se le han realizado varios cambios para mejorar la estética y facilitar el montaje.

* Bajar el Arduino Mega 2560 para que los cables no levanten la tapa
  > Antes al poner la tapa los cables la levantaban, para evitar que siguiera ocurriendo eso, se ha baja el Arduino todo lo posible.

* Modificar donde va puesto el conversor DC/DC para que se ponga con un tornillo
  > El conversor fue la última implementación. Al hacer el diseño anterior no había llegado aún, y por tanto toco "inventarse" como ponerlo. Ahora que ya lo tenemos preparamos para que se ponga fácilmente con un tornillo y otra pieza impresa que lo mantendrá sujeto.

* Cambiar el hueco del interruptor para que no vaya a presión
  > En las últimas versiones se ponía el interruptor a presión. Como esto era muy incómodo, tanto para ponerlo como para sacarlo, se ha preparado para que en esta nueva versión se usen unas tuercas para dejarlo fijado.

* Ampliar el hueco para poner y sacar la tapa
  > El hueco que habíamos dejado en la tapa anterior era tan pequeño que no cabía el dedo, y por tanto era difícil de sacar una vez puesto.

* Dejar unas letras sobre las ruedas para pasar los cables por detrás
  > Hasta ahora estaba dejando unos soportes para pasar los cables por detrás y así que no estuviesen por el medio. Para mejorar un poco la estética y facilitar pasar los cables, he preparado unas letras PIERO sobre cada rueda y dos | | detrás de la batería (referenciando a la versión). Con esto no es necesario usar soportes en esas partes y mantienen los cables fijos.

* Hacer más grande el hueco donde van los motores de la cubierta inferior
  > Para evitar postprocesamiento, ya que tocó limar la última vez.

Con estos cambios el montaje fue mucho más cómodo y el resultado ha sido inmejorable.

El nuevo chasis sería el que se puede observar en la imagen:

![Nuevo Chasis 1.1](https://github.com/user-attachments/assets/21f22e85-1067-4ab8-874f-d53fd4a4be18)

### Croquis del modelo
Y con ello, los archivos pdf con los diferentes croquis del modelo:

> [Croquis del Chasis 1.1](https://github.com/andresgarp/PIERO/blob/master/Croquis/Croquis1.1/Chasis_1.1.pdf)

> [Croquis de la tapa](https://github.com/andresgarp/PIERO/blob/master/Croquis/Croquis1.1/Tapa.pdf)

> [Croquis de la cubierta inferior 1.1](https://github.com/andresgarp/PIERO/blob/master/Croquis/Croquis1.1/CubiertaInferior1.1.pdf)

> [Modelos 3D](https://github.com/andresgarp/PIERO/tree/master/Modelos3D)

# Impresión
Una vez con el modelo finalizado, como en las otras versiones, lo laminamos con Ultimaker Cura. Esta vez ha tardado 26h y pesaba únicamente 235g (contando soportes).

![Modelo Laminado en Ultimaker Cura](https://github.com/user-attachments/assets/e3764da8-d0da-4423-b2b6-4fc9d11070a1)

Una vez obtenemos el ```.gcode``` lo imprimimos con nuestra **Anycubic Kobra**.

![Foto Impresión](https://github.com/user-attachments/assets/005de37c-5aac-4347-a51d-df502a35694a)

https://github.com/user-attachments/assets/71f88e2b-d671-4414-b0e4-4ace9198a038



# Montaje
Al finalizar la impresión el siguiente paso es quitar todos los soportes. El resultado una vez acabada esta tarea:

![Chasis Arriba](https://github.com/user-attachments/assets/3057c06a-d84e-44e9-862a-1103c845a7e0)
![Chasis Abajo](https://github.com/user-attachments/assets/b1c6ec6a-4776-4305-806f-2add63b0c7ce)

> Se pueden ver en las fotos el voltímetro ya puesto. Al ir a hacer las fotos lo tenía puesto y no me molesté en quitarlo.


https://github.com/user-attachments/assets/58a825de-1b6e-4cdd-9c98-b79585ad0c68


Una vez estamos en este punto, ya únicamente queda poner todos los componentes y cablearlo. Para ello hemos seguido lo que se especifica más a detalle en la página [Montaje del PIERO](https://github.com/andresgarp/PIERO/wiki/Montaje-del-PIERO). Donde, a forma de resumen, se han usado tuercas de inserción por calor para atornillar los componentes.

Quedando el siguiente resultado:

https://github.com/user-attachments/assets/5a026357-3746-4075-8e0c-13a2de3682ca


Por último queda cablear. De nuevo siguiendo las especificaciones que se indican en la entrada del montaje, más específicamente en [Cableado](https://github.com/andresgarp/PIERO/wiki/Montaje-del-PIERO#cableado), conectamos todos los cables.

https://github.com/user-attachments/assets/0e9be8a9-9ff9-4fb8-800f-35d9c08ee9ff


Una vez comprobado que todo funciona correctamente, y que no hay que manipular más los cables y los diferentes componentes, podemos cerrarlo completamente añadiéndole la tapa y la cubierta inferior.

https://github.com/user-attachments/assets/e0e61700-ac97-44e1-8aff-d26c465638d8
