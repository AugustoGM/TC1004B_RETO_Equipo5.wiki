Otro paso importante para el funcionamiento completo de todo el sistema, fue la creación de la aplicación, que tendrá como objetivo el leer todos los datos que los sensores estén detectando gracias a la ESP32 con lo que se van mandando a la firebase y asimismo la app leerá estos datos de la firebase y los mostrara en la aplicación. Además de que la aplicación tendrá también el funcionamiento de poder poner un dígito y un nombre de usuario el cual se mandará a la firebase y con ello el display podrá acceder a la firebase leyendo este número y mostrándolo en el display de 7 segmentos.

Primeramente entraremos a App Inventor IMT en la siguiente liga: http://www.appinventor.mit.edu

Posteriormente le daremos en create Apps! y podremos iniciar sesión con google o crear una cuenta, después crearemos un proyecto para la visualización de la pantalla del celular que se verá de la forma siguiente:

<img width="651" alt="Captura de Pantalla 2022-11-25 a la(s) 17 33 22" src="https://user-images.githubusercontent.com/118226099/204063172-4ba76e6f-93ed-476e-a9e1-8039b6af1764.png">

Ahora le añadiremos labels que mostrarán cada una de nuestras variables que se leerán desde la firebase y también añadiremos otros labels en 0 los cuales serán los datos que se estarán leyendo de cada sensor y que se irán imprimiendo en la aplicación. Continuaremos poniendo un txt para que el usuario pueda insertar el numero y su nombre, y por último un botón de enviar que estará encargado de mandar este numero y el nombre a la firebase. La pantalla de nuestro proyecto en MIT App inventor completa quedaría de la siguiente forma ya con todo lo que vamos a requerir para el funcionamiento completo, así como las 5 variables de los sensores conectados a la ESP32.

<img width="462" alt="Captura de Pantalla 2022-11-28 a la(s) 0 38 15" src="https://user-images.githubusercontent.com/118226099/204210222-b9c2e56f-9d39-4ae3-97fa-429bb62953f8.png">

Otro punto importante esque debemos de añadir el elemento de la firebase en la aplicación para que se pueda leer correctamente, arrastrando este elemento abajo del celular que se observa en la pantalla, le daremos click y del lado derecho nos aparecerá un menú de **Properties** en el que debemos de ingresar el **api Key** de nuestra firebase y también el **URL**, al igual que donde dice **ProjectBucket** se deberá poner el nombre donde se estén poniendo todos los datos que captan los sensores en la firebase, en nuestro caso se llama **"test"** que es donde se estan mostrando todos los datos de los sensores en la firebase:


<img width="474" alt="Captura de Pantalla 2022-11-25 a la(s) 17 28 22" src="https://user-images.githubusercontent.com/118226099/204062986-6bccd35a-5b6c-48ef-936e-8c67a481d518.png">


<img width="223" alt="Captura de Pantalla 2022-11-25 a la(s) 17 30 27" src="https://user-images.githubusercontent.com/118226099/204063070-0abb9a64-3fb8-4be5-8755-abb3242030c3.png">

Primeramente es importante explicar que Los valores de usuario y número se están mandando a la firebase con ayuda de este apartado de bloques en la aplicación, el cual indica que al dar click en el botón enviar se va a llamar a nuestra firebase la cual guardara el primer dato con la etiqueta de nombre y el segundo dato con la etiqueta de usuario que se están poniendo en los txt respectivos de la aplicación y se irán mostrando en la firebase con el nombre que le pusimos en las **etiquetas rosas**; además de que se observa que en el **ValueToStore** de número se tiene un **bloque de math** debido a que como es formato de números lo que se esta guardando en ese **txt** necesitamos que se envíe correctamente como un número.

<img width="585" alt="Captura de Pantalla 2022-11-28 a la(s) 0 44 56" src="https://user-images.githubusercontent.com/118226099/204211322-ece9c9c3-c014-4d60-911f-96d46d8d64be.png">

Pudiéndolo poner a prueba en nuestro teléfono celular el cual mostrará los datos que están captando los sensores en ese preciso momento y también estará tomando los valores de usuario que estamos mandando a la base de datos de firebase de numero y nombre que también se escribirán en el apartado de **"Usuario:"** y **"Número:"**. Al igual se observa que estos datos se mandan a la firebase correctamente y se imprimen en el apartado de **"test"** correctamente junto con los otros sensores que se están leyendo en la firebase y a su vez en la app.

<img width="341" alt="Captura de Pantalla 2022-11-28 a la(s) 0 39 02" src="https://user-images.githubusercontent.com/118226099/204210347-845113d4-da9d-4734-9fac-7dcf1a0beb44.png">

<img width="330" alt="Captura de Pantalla 2022-11-28 a la(s) 0 48 26" src="https://user-images.githubusercontent.com/118226099/204212027-e305392b-d809-4825-ab46-671f273b9510.png">

Continuando con la explicación, ahora los datos que se estarán enviando desde el código de Arduino a la firebase se estarán leyendo también por la aplicación; con lo que el siguiente conjunto de bloques muestra que cuando la firebase este cambiando progresivamente se va  a obtener la etiqueta con el **get tag** y en los **recuadros rosas** deberemos de poner el nombre de las etiquetas que nosotros declaramos en el código de Arduino o también lo puedes checar como se esta mandando el nombre de la etiqueta en la firebase para que se puedan obtener estos datos correctamente. Gracias a esto, con la ayuda finalmente del **bloque verde obscuro** de **set** podremos hacer que los label que inicialmente teníamos marcados con 0, puedan ir poniendo los datos que se están constantemente cambiando en la firebase y esto con ayuda del **bloque naranja** de **get Value** con ello se obtendrán estos datos para irlos constantemente cambiando también en la app gracias a que formamos un ciclo completo con la ayuda de **if** y **else if**.

<img width="399" alt="Captura de Pantalla 2022-11-28 a la(s) 0 55 31" src="https://user-images.githubusercontent.com/118226099/204213147-12fb5bbe-769c-41fc-9ba2-814a23a92825.png">

En conjunto con los condicionales **if** que con la ayuda de los bloques para obtener los datos de la firebase, tendremos que agregar más **else if**, abriremos la tuerca que aparece en **azul** y arrastraremos el bloque de **else if** para el lado derecho y de esta forma añadiremos más bloques condicionales para poder poner los demás etiquetas de lectura de los sensores.

<img width="676" alt="Captura de Pantalla 2022-11-28 a la(s) 0 57 07" src="https://user-images.githubusercontent.com/118226099/204213400-b26bad06-7120-40a7-8ec4-3e405619ee22.png">

Finalmente podremos tener el funcionamiento completo de todo lo que implica la aplicación y la lectura de los datos de la firebase, así como también la implementación correcta del poder mandar los valores que la persona pueda ir poniendo en usuario y nombre para que se escriban correctamente dentro de la firebase y a su vez también poder leerlos de la firebase para mostrarlos en la aplicación.

