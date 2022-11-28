Firebase es una plataforma de desarrollo de Google, que brinda herramientas para crear y mejorar aplicaciones, incluyendo servicios como análisis, autenticación, bases de datos, configuración, y almacenamiento de archivos, los cuales cuentan con almacenamiento en la nube.
Se creará un proyecto de Firebase con una base de datos en tiempo real y se usará el ESP32 para almacenar y leer datos de dicha base. El ESP32 puede interactuar con la base de datos mediante su conexión a internet.
Además, usaremos estos servicios para lograr conectar una aplicación móvil y un código en Python que funcionen en conjunto con el ESP32 para leer y almacenar datos en la base creada.

![image](https://user-images.githubusercontent.com/105377449/204257304-ac4b94a4-e3eb-48d5-a71f-b170c54a8ce6.png)

Primeramente, se inicia sesión en Firebase o se crea una en caso de no contar con ella e iremos al apartado de crear proyecto, para después poder crear uno nuevo o abrir alguno que ya hayamos iniciado con anterioridad.

![image](https://user-images.githubusercontent.com/105377449/204257958-86eb06ac-6f82-453b-8219-9713da7dc2a4.png)

Al crear un proyecto el primer paso es nombrarlo.

![image](https://user-images.githubusercontent.com/105377449/204258872-95704041-d238-478c-af0a-52ffb202b6fc.png)

Seguido de esto, se da la opción de habilitar Google Analytics, la cual no es necesaria para esta actividad.

![image](https://user-images.githubusercontent.com/105377449/204259077-855a6cdd-8b99-469e-b970-3e33f4f69e06.png)

Con esto hecho, esperamos a que se cree el proyecto y podremos acceder a la página principal que servirá como consola del mismo.

![image](https://user-images.githubusercontent.com/105377449/204259737-b657c70a-9c48-4249-9694-f4a102032906.png)

Ahora se establecerán los métodos de autenticación para la aplicación, seleccionando la opción Authentificacion ubicada en Categorías de producto > Compilación > Authentification.

![image](https://user-images.githubusercontent.com/105377449/204260644-8dc4879e-074b-4017-b94d-6a727c34ec79.png)

En donde al dar Comenzar, visualizaremos todas las opciones disponibles, como permitir la autentificación por correo electrónico o por diferentes redes sociales, así como para habilitarla a usuarios anónimos.

![image](https://user-images.githubusercontent.com/105377449/204261163-fd0337bf-0ac2-4ae9-9745-3a44eb141356.png)

Para este proyecto se habilitará a usuarios anónimos, en donde solo se requerirá de la creación de una cuenta temporal.

![image](https://user-images.githubusercontent.com/105377449/204261847-49190cad-126a-472a-9bf8-efe4d1cd2c7f.png)

Una vez hecho esto, dentro de Compilación crearemos una base de datos que reciba datos en tiempo real.

![image](https://user-images.githubusercontent.com/105377449/204262345-579a0dd1-5308-48e9-8dd9-3bf0a66710a9.png)

En donde solo seleccionaremos Comenzar y podremos configurar esta nueva base, estableciendo primeramente la localización más cercana.

![image](https://user-images.githubusercontent.com/105377449/204262657-a257f354-702a-4c2f-813e-7449578579fe.png)

Después, seleccionamos las reglas de seguridad, las cuales en este caso serán en modo prueba, lo que permitirá la edición de terceros a nuestra base de datos.

![image](https://user-images.githubusercontent.com/105377449/204262928-7eafccc9-d849-4c1e-9eac-afb925ba2f35.png)

Ahora ya podemos ver nuestra base de datos, así como el URL que será necesario a la hora de codificar, además, desde el menú podemos acceder a la configuración del proyecto, donde podremos ver los demás datos a tener en cuenta, como la API Key

![image](https://user-images.githubusercontent.com/105377449/204263850-83b01066-a85b-42fb-bfe2-8fb428817f2d.png)

Con lo que ya tendremos nuestra base de datos lista para recibir valores.


