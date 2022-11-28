Ahora se tiene como primera instancia el conectar el display de 7 segmentos a la protoboard, por lo que primeramente se utilizaron las siguientes conexiones tomando como base el siguiente diagrama el cual indicaba correctamente donde se iba a conectar cada pin para formar el número correctamente donde se iba a conectar cada uno de los jumpers, así como también el conectar correctamente la tierra al display: 

<img width="802" alt="Captura de Pantalla 2022-11-25 a la(s) 16 35 10" src="https://user-images.githubusercontent.com/118226099/204060642-10690aa4-665b-47af-97c8-f2686cd44f06.png">

Con lo que pudimos correctamente hacer las conexiones pertinentes con la protoboard, las cuales se pueden observar en la siguiente fotografía, por lo cual posteriormente a eso tuvimos un código base para Arduino el cual contenía los números expresados en 0 y 1 para poder mostrar correctamente lo que iba a prender nuestro display





En este apartado se observan los números del 1 al 9 representados con 0 y 1 que son las letras que se van a encender dependiendo del diagrama para formar el número, también un 10 ya que a partir de este número en adelante se mandará un guión debido a que es un requisito que nos pide para cumplir con toda la funcionalidad del display, después se realizo que se pudieran leer los datos de la firebase de esta forma con la app inventor se inserta el dígito y el nombre del usuario y esto mismo se enviará a la firebase donde el esp32 lo leerá y lo mandará al display con el siguiente apartado de código:




Una cosa importante de este apartado fue que como siempre el dígito que el usuario inserte en la app inventor será un string, en este caso en el código de Arduino tuvimos que hacer que ese string que se toma de la base de firebase y lo convierte a int para que sea un número que se pueda posteriormente mostrar correctamente en el display de esta forma:





También se muestra en otro caso el guión si esque el dígito que se inserta es mayor a 9, y se ve de esta forma representado en el display:



Por último se ocupo de un código base para conectar este dígito que se inserta con el programa de Python haciendo que Python pueda mandar un mensaje a la app Inventor que se va a mostrar en la aplicación, el cual indicara que el número es mayor a 9 y de otra forma si esque el número es menor que 9, se leerá correctamente dentro de python mostrándolo en la consola y también mandándolo a python para que así también el ESP32 lo pueda leer de la base de datos. Primeramente observamos que el código de python va a inicializar la firebase con nuestros datos que fueron copiados del apartado de la firebase

<img width="910" alt="Captura de Pantalla 2022-11-27 a la(s) 22 46 59" src="https://user-images.githubusercontent.com/118226099/204196055-60730e5c-1dbd-4642-8069-7f159386de29.png">

Después inicializamos una variable para inicializarla la firebase con los datos que se ecuentran en config, y con la ayuda del .child se puede llamar el apartado de **"test"** de nuestra firebase haciendo que con el condicional primer condicional if se obtenga el valor del numero y siguiendo con el segundo condicional if pueda tomar en cuenta ese numero y compararlo si esque es mayor a 9, se imprimirá en la firebase en el campo usuario que el elemento es mayor a 9, en la app del celular en se mostrará en **"Usuario:"** ese mensaje y finalmente en el display se mostrará el guión

<img width="1065" alt="Captura de Pantalla 2022-11-27 a la(s) 22 51 11" src="https://user-images.githubusercontent.com/118226099/204196512-8e127db0-b1e1-4ed2-8f51-f9f2b3ae27bc.png">

<img width="333" alt="Captura de Pantalla 2022-11-27 a la(s) 22 51 22" src="https://user-images.githubusercontent.com/118226099/204196542-aafcb2a7-4973-428d-9210-0e70ae10a8b4.png">

También es importante mencionar que todos los otros valores se van a estar leyendo de la firebase y escribiéndolos en la consola de python que se observa de esta forma:

<img width="327" alt="Captura de Pantalla 2022-11-27 a la(s) 22 45 18" src="https://user-images.githubusercontent.com/118226099/204195883-4903861d-c955-4927-bd15-8a855872d66d.png">

<img width="221" alt="Captura de Pantalla 2022-11-27 a la(s) 22 45 36" src="https://user-images.githubusercontent.com/118226099/204195915-ae766bd1-81a7-4d63-a83d-7c2a275b025e.png">



