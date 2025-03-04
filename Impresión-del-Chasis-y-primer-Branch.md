Esta semana se ha traído a la vida el diseño 3D del chasis que modelamos la semana pasada. Además se ha aprendido el funcionamiento de las ramificaciones de GitHub realizando el primer "*Branch*" en el repositorio grupal.

### ÍNDICE
1. [Impresión del Chasis](https://github.com/andresgarp/PIERO/wiki/Impresi%C3%B3n-del-Chasis-y-primer-Branch#impresi%C3%B3n-del-chasis)
2. [Primer Branch](https://github.com/andresgarp/PIERO/wiki/Impresi%C3%B3n-del-Chasis-y-primer-Branch#primer-branch)

# Impresión del Chasis
Con el modelo hecho en SolidWorks lo exportamos a `.stl` para abrirlo en nuestro slicer. En este caso hemos usado *Ultimaker Cura*, con el cual hemos obtenido el archivo `.gcode`.

![Captura de pantalla de Cura, donde está el chasis laminado indicando el número de capas, el peso, los metros de filamento y el tiempo de impresión](https://github.com/user-attachments/assets/ec946627-e658-4f31-a22b-061087a44155)

Durante las próximas horas estuvo imprimiéndose.

<img src="https://github.com/user-attachments/assets/4831c1a8-56a9-46b3-a5dd-5a9a30596ddb" width="400">

<img src="https://github.com/user-attachments/assets/dd0ef7ba-89d2-405b-be60-aad6cd4fe8ee" width="400">

<img src="https://github.com/user-attachments/assets/d9a3fc15-ab0b-4a5d-8c3f-918137cf6bb9" width="400">

<img src="https://github.com/user-attachments/assets/f73d0c7a-9920-4457-94e5-df529dfd20d9" width="400">

<img src="https://github.com/user-attachments/assets/c43bc464-c7d8-491b-854d-e722c60d634e" width="400">

<img src="https://github.com/user-attachments/assets/40c0cab3-b39e-4336-8a77-14710ba41637" width="400">

<img src="https://github.com/user-attachments/assets/7dc7f90b-6d44-46a7-a5fb-d5c36f8e85fe" width="400">

---

Obteniendo finalmente el chasis con los soportes

<img src="https://github.com/user-attachments/assets/a1794608-8dcf-4db0-9ffe-804e8f7e8fae" width="500">

<img src="https://github.com/user-attachments/assets/f245227a-843e-49ac-80a5-7889bf822aa1" width="500">

En cual toco realizar la limpieza de post-impresión pertinente hasta obtener el chasis que usaremos para nuestro robot.

<img src="https://github.com/user-attachments/assets/65d801f7-a70b-498c-9e1d-b76bfe9c7b93" width="500">

<img src="https://github.com/user-attachments/assets/1e5cb4b4-b1fc-4eb8-85f3-3bc5dbed4a48" width="500">

Ahí será donde iremos anidando nuestros componentes en las siguientes semanas para montar el robot en su totalidad.

# Primer Branch
Para esta semana se nos pidió realizar el primer Branch en el repositorio grupal. Para ello cada uno creo un Branch con su nombre desde el mismo GitHub, y añadiendo el repositorio grupal a Matlab subimos cada unos su controlador para la señalización de las luces ahí. Siguiendo el código de colores:
- Verde: no obstáculo
- Azul: obstáculo derecha
- Roja: obstáculo izquierdo
- Roja parpadeante: obstáculo a ambos lados

Y eso mismo hemos modelado en Simulink
![Modelo de Señalización de las luces en Simulink](https://github.com/user-attachments/assets/718c6d9d-cb63-4612-beb5-325ebf7a0f21)

Y luego al subirlo a nuestra ramificación ya tendríamos nuestro primer Branch

<img src="https://github.com/user-attachments/assets/6cc9532f-f0f1-4edb-abe9-cf8211157291" width="600">

<img src="https://github.com/user-attachments/assets/b36a4292-4c49-47ec-ac54-9411e79939f4" width="1500">


