Otro paso importante para el funcionamiento completo de todo el sistema, fue la creación de la aplicación, que tendrá como objetivo el leer todos los datos que los sensores estén detectando gracias a la ESP32 con lo que se van mandando a la firebase y asimismo la app leerá estos datos de la firebase y los mostrara en la aplicación. Además de que la aplicación tendrá también el funcionamiento de poder poner un dígito y un nombre de usuario el cual se mandará a la firebase y con ello el display podrá acceder a la firebase leyendo este número y mostrándolo en el display de 7 segmentos.

Primeramente entraremos a App Inventor IMT en la siguiente liga: http://www.appinventor.mit.edu

Posteriormente le daremos en create Apps! y podremos iniciar sesión con google o crear una cuenta, después crearemos un proyecto para la visualización de la pantalla del celular que se verá de la forma siguiente:

<img width="651" alt="Captura de Pantalla 2022-11-25 a la(s) 17 33 22" src="https://user-images.githubusercontent.com/118226099/204063172-4ba76e6f-93ed-476e-a9e1-8039b6af1764.png">

Ahora le añadiremos labels que mostrarán cada una de nuestras variables que se leerán desde la firebase y también añadiremos otros labels en 0 los cuales serán los datos que se estarán leyendo de cada sensor y que se irán imprimiendo en la aplicación. Continuaremos poniendo un txt para que el usuario pueda insertar el numero y su nombre, y por último un botón de enviar que estará encargado de mandar este numero y el nombre a la firebase. La pantalla de nuestro proyecto en MIT App inventor completa quedaría de la siguiente forma ya con todo lo que vamos a requerir para el funcionamiento completo, así como las 5 variables de los sensores conectados a la ESP32.

<img width="462" alt="Captura de Pantalla 2022-11-28 a la(s) 0 38 15" src="https://user-images.githubusercontent.com/118226099/204210222-b9c2e56f-9d39-4ae3-97fa-429bb62953f8.png">

Otro punto importante esque debemos de añadir el elemento de la firebase en la aplicación para que se pueda leer correctamente, arrastrando este elemento abajo del celular que se observa en la pantalla, le daremos click y del lado derecho nos aparecerá un menú de **Properties** en el que debemos de ingresar el api Key de nuestra firebase y también el URL, al igual que donde dice ProjectBucket se deberá poner el nombre donde se estén poniendo todos los datos que captan los sensores en la firebase, en nuestro caso se llama **"test"** que es donde se estan mostrando todos los datos de los sensores en la firebase:


<img width="474" alt="Captura de Pantalla 2022-11-25 a la(s) 17 28 22" src="https://user-images.githubusercontent.com/118226099/204062986-6bccd35a-5b6c-48ef-936e-8c67a481d518.png">


<img width="223" alt="Captura de Pantalla 2022-11-25 a la(s) 17 30 27" src="https://user-images.githubusercontent.com/118226099/204063070-0abb9a64-3fb8-4be5-8755-abb3242030c3.png">

Pudiéndolo poner a prueba en nuestro teléfono celular el cual mostrará los datos que están captando los sensores en ese preciso momento y también estará tomando los valores de usuario que estamos mandando de numero y nombre que también se escribirán en el apartado de **"Usuario:"** y **"Número:"**, Primeramente es importante explicar que Los valores de usuario y número se están mandando a la firebase con ayuda de este apartado de bloques en la aplicación, el cual indica que al dar click en el botón enviar se va a llamar a nuestra firebase la cual guardara el primer dato con la etiqueta de nombre y el segundo dato con la etiqueta de usuario que se estan poniendo en los txt respectivos de la aplicación y se irán mostrando en la firebase con el nombre que le pusimos en las etiquetas rosas; además de que se observa que en el ValueToStore de numero se tiene un bloque de math debido a que como es formato de numeros lo que se esta guardando en ese txt necesitamos que se envíe correctamente como un número.

<img width="585" alt="Captura de Pantalla 2022-11-28 a la(s) 0 44 56" src="https://user-images.githubusercontent.com/118226099/204211322-ece9c9c3-c014-4d60-911f-96d46d8d64be.png">

Pudiéndolo poner a prueba en nuestro teléfono celular el cual mostrará los datos que están captando los sensores en ese preciso momento y también estará tomando los valores de usuario que estamos mandando a la base de datos de firebase de numero y nombre que también se escribirán en el apartado de **"Usuario:"** y **"Número:"**. Al igual se observa que estos datos se mandan a la firebase correctamente y se imprimen en el apartado de **"test"** correctamente junto con los otros sensores que se están leyendo en la firebase y a su vez en la app.

<img width="341" alt="Captura de Pantalla 2022-11-28 a la(s) 0 39 02" src="https://user-images.githubusercontent.com/118226099/204210347-845113d4-da9d-4734-9fac-7dcf1a0beb44.png">




Con ello podemos definir el código que tenemos en python el cual ayuda a este apartado, debido a que cuando el número sea menor que 9 se mantendrá en el campo de usuario el nombre de la persona que se mando por la app inventor ya que de esta forma se observan los bloques de la app Inventor, los cuales se indican con este apartado que ayuda a que cuando la persona ingrese los datos en los campos de texto y le de click al botón enviar, se obtendrán estos datos y se mandarán a la firebase de forma correcta

<img width="693" alt="Captura de Pantalla 2022-11-27 a la(s) 14 12 40" src="https://user-images.githubusercontent.com/118226099/204157482-f6e36f26-47b6-427e-9d0a-e9cdc3a5bb10.png">

Por otra parte tenemos este apartado de bloques que hace que de la firebase se puedan ir leyendo todos los datos correctamente y también se pueda leer el apartado de usuario para que con ayuda del código de python cuando el dígito sea mayor que 9 en este campo de usuario pueda leer el mensaje de "El número es mayor que 9" que se envía de python a la firebase y pueda obtener el valor y así mostrarlo en el campo de usuario:

<img width="531" alt="Captura de Pantalla 2022-11-27 a la(s) 14 15 13" src="https://user-images.githubusercontent.com/118226099/204157593-e66286fa-5158-4fbb-87f2-fe6b1b41eb48.png">


Y por último se mostrará en el caso de que ingresemos un número mayor a 9 como en esta caso ingresamos un 12 y se mostrará en la pantalla de la app que el valor que ingresamos es mayor a 9 debido a que como tenemos el código de python hacemos una condicional la cual identifique este caso y mande el mensaje a la firebase


 y también se observa en nuestro display que se muestra un guión debido a que es mayor que 9, en la base de datos de firebase se observa que datos se están leyendo y que el mensaje esta saliendo también en la firebase:

