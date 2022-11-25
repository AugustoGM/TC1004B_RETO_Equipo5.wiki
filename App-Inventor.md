Otro paso importante para el funcionamiento completo de todo el sistema, fue la creación de la aplicación que tendrá como objetivo el leer todos los datos que los sensores estén detectando que estos mismos gracias a la ESP32 se van mandando a la firebase la cual tendrá como objetivo mandar estos mismos datos a la aplicación. Además de que la aplicación tendrá también el funcionamiento de poder poner un dígito y un nombre de usuario, por lo que el dígito que se ponga se mostrará en el display que esta conectado en la protoboard a la ESP32.

Primeramente entraremos a App Inventor IMT en la siguiente liga: http://www.appinventor.mit.edu

Posteriormente le daremos en create Apps! y podremos iniciar sesión con google o crear una cuenta, después crearemos un proyecto para la visualización de la pantalla del celular que se verá de la forma siguiente:

<img width="651" alt="Captura de Pantalla 2022-11-25 a la(s) 17 33 22" src="https://user-images.githubusercontent.com/118226099/204063172-4ba76e6f-93ed-476e-a9e1-8039b6af1764.png">

Ahora le añadiremos labels que mostrarán cada una de nuestras variables que se leerán desde la firebase y también añadiremos otros labels en 0 los cuales serán las cantidades que se estarán leyendo de cada sensor y que se irán imprimiendo en la aplicación. Continuaremos poniendo un txt para que el usuario pueda insertar el dígito y su nombre, y por último un botón de enviar que estará encargado de mandar este dígito y el nombre a la firebase que posteriormente el dígito que se imprima en la firebase se mostrará en nuestro display.
<img width="577" alt="Captura de Pantalla 2022-11-25 a la(s) 17 27 24" src="https://user-images.githubusercontent.com/118226099/204062956-6f287e8a-cd17-4a50-b94e-bf1723e2452f.png">


Otro punto importante esque debemos de añadir el elemento de la firebase en la aplicación para que se pueda leer correctamente, arrastrando este elemento abajo del celular que se observa en la pantalla, le daremos click y del lado derecho nos aparecerá un menú de **Properties** en el que debemos de ingresar el api Key de nuestra firebase y también el URL, al igual que donde dice ProjectBucket se deberá poner el nombre donde se estén poniendo todos los datos que captan los sensores en la firebase, en nuestro caso se llama **"test"** que es donde se estan mostrando todos los datos de los sensores en la firebase:


<img width="474" alt="Captura de Pantalla 2022-11-25 a la(s) 17 28 22" src="https://user-images.githubusercontent.com/118226099/204062986-6bccd35a-5b6c-48ef-936e-8c67a481d518.png">


<img width="223" alt="Captura de Pantalla 2022-11-25 a la(s) 17 30 27" src="https://user-images.githubusercontent.com/118226099/204063070-0abb9a64-3fb8-4be5-8755-abb3242030c3.png">


<img width="400" alt="Captura de Pantalla 2022-11-25 a la(s) 17 31 11" src="https://user-images.githubusercontent.com/118226099/204063091-f68fbefc-a77b-4ae1-8e52-17fbcd5671b6.png">

Pudiéndolo poner a prueba en nuestro teléfono celular el cual mostrará los datos que están captando los sensores en ese preciso momento y se mostrará de la siguiente forma ya pudiendo poner el dígito y el nombre que queramos que de la misma forma ese dígito se estará mandando al display, Acá se observa que mandamos un 6 como dígito y se observa en el display y también se observan los datos que en ese momento los sensores estaban captando:

<img width="350" alt="Captura de Pantalla 2022-11-25 a la(s) 17 41 58" src="https://user-images.githubusercontent.com/118226099/204063461-bb714860-b1d9-4a68-96e4-4cc312b81a19.png">

<img width="450" alt="Captura de Pantalla 2022-11-25 a la(s) 17 43 33" src="https://user-images.githubusercontent.com/118226099/204063532-ecff680f-a2a8-4a88-90bb-7cc0c04323a1.png">

<img width="958" alt="Captura de Pantalla 2022-11-25 a la(s) 17 47 11" src="https://user-images.githubusercontent.com/118226099/204063695-7d75d7ff-227a-4ced-980c-d77005143779.png">

Y por último se mostrará en el caso de que ingresemos un número mayor a 9 como en esta caso ingresamos un 12 y se mostrará en la pantalla de la app que el valor que ingresamos es mayor a 9 y también se observa en nuestro display que se muestra un guión debido a que es mayor que 9, en la base de datos de firebase se observa que datos se están leyendo y que el mensaje esta saliendo también en la firebase:

