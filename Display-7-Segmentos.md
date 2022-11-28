Empezando con la implementación del display de 7 segmentos, se utilizaron diferentes conexiones tomando como base el siguiente diagrama el cual indicaba correctamente donde se iba a conectar cada pin para formar el número deseado de manera adecuada, así como también el conectar correctamente la tierra (GND) al display.

<img width="802" alt="Captura de Pantalla 2022-11-25 a la(s) 16 35 10" src="https://user-images.githubusercontent.com/118226099/204060642-10690aa4-665b-47af-97c8-f2686cd44f06.png">

Además de que en el código de Arduino en el apartado de int LEDS se tienen que declarar correctamente el número de los pines que están conectados a la ESP32 para mostrar correctamente la funcionalidad de la representación de los números.

<img width="562" alt="Captura de Pantalla 2022-11-27 a la(s) 22 57 41" src="https://user-images.githubusercontent.com/118226099/204197251-f53cc751-79bb-40c1-bfa4-01f1ca4e8ab4.png">

Con lo que pudimos correctamente hacer las conexiones pertinentes con la protoboard por lo cual posteriormente a eso tuvimos un código base para Arduino el cual contenía los números expresados en 0 y 1 para poder mostrar correctamente lo que iba a prender nuestro display. En este apartado se observan los números del 1 al 9 representados con 0 y 1 que son las letras que se van a encender dependiendo del diagrama para formar el número, también un 10 ya que a partir de este número en adelante se mandará un guión debido a que es un requisito que nos pide para cumplir con toda la funcionalidad del display, después se realizo que se pudieran leer los datos de la firebase de esta forma con la app inventor se inserta el dígito y el nombre del usuario y esto mismo se enviará a la firebase donde el ESP32 lo leerá y lo mandará al display con el siguiente apartado de código. Creando también el número inicial que va a recibir la firebase que en este caso es 0, lo que ocuparemos después para que cuando se convierta el "numero1" a valor tipo int y poderlo declarar también en el "numero2" para que lo pueda leer de la firebase.

<img width="490" alt="Captura de Pantalla 2022-11-27 a la(s) 22 58 11" src="https://user-images.githubusercontent.com/118226099/204197315-61d54d8d-6176-4602-b624-87b4009ed399.png">

Siguiendo con la función de void en la cual pondremos los 10 casos para que se llame a cada valor que tendrá el display dependiendo del valor de entrada que este en la firebase, poniendo los primeros 9 casos que llamaran a los arreglos de los números declarados anteriormente con lo cual se prenderán las Letras de los LEDS del display dependiendo de cada caso.

<img width="724" alt="Captura de Pantalla 2022-11-27 a la(s) 23 47 29" src="https://user-images.githubusercontent.com/118226099/204203187-c1eb0288-fb14-4287-b606-4b078627e7a0.png">

<img width="639" alt="Captura de Pantalla 2022-11-27 a la(s) 23 47 51" src="https://user-images.githubusercontent.com/118226099/204203234-ef2b6154-7c97-42e7-9e90-43313378ab4e.png">

En otro caso con el ultimo caso de default en Arduino estamos haciendo que cuando los números que se van insertando en la app sean mayor que 9 se puedan mostrar en el display un guion el cual declaramos en el arreglo anteriormente de "ten" el cual prende solo el LED de la letra **g** para que se pueda mostrar un guión.

<img width="629" alt="Captura de Pantalla 2022-11-27 a la(s) 23 44 39" src="https://user-images.githubusercontent.com/118226099/204202838-68055e87-3d94-4885-a1f9-d12f11435fc9.png">

**La forma representada de cuando un número es mayor a 9: (Se representará en guión)**

<img width="143" alt="Captura de Pantalla 2022-11-27 a la(s) 22 54 30" src="https://user-images.githubusercontent.com/118226099/204196886-739b1e07-f5e0-4f7e-bca9-d52d36189faa.png">

Una cosa importante de este apartado fue que como siempre el numero que el usuario inserte en la app inventor será un string, en este caso en el código de Arduino tuvimos que hacer que ese string que se esta mandando de la app inventor a la firebase, el display lo pueda tomar de la base de firebase como un int por lo que hicimos que se convierta ese string que se esta obteniendo con el getString a int con la función de toInt para que sea un número que se pueda posteriormente mostrar correctamente en el display de esta forma: (En este caso probamos con el 6)

<img width="113" alt="Captura de Pantalla 2022-11-27 a la(s) 23 03 08" src="https://user-images.githubusercontent.com/118226099/204197809-14305731-66b3-49af-9405-775ea55c5e30.png">

<img width="666" alt="Captura de Pantalla 2022-11-27 a la(s) 22 54 04" src="https://user-images.githubusercontent.com/118226099/204196823-e203e545-ee08-42f8-bef1-699e5faae29c.png">

<img width="332" alt="Captura de Pantalla 2022-11-27 a la(s) 23 32 45" src="https://user-images.githubusercontent.com/118226099/204201372-0807e6e8-57a7-4e39-8614-b91b56037f37.png">

<img width="327" alt="Captura de Pantalla 2022-11-27 a la(s) 23 37 43" src="https://user-images.githubusercontent.com/118226099/204202006-324bd129-451d-4c12-a578-c490feb2af3e.png">

Ahora por último se ocupo de un código base para conectar este dígito que se inserta con el programa de Python haciendo que Python pueda mandar un mensaje a la firebase en el campo de "usuario" que se va a mostrar en la aplicación tambíen en el apartado de usuario , el cual indicara que el número es mayor a 9 y se leerá correctamente dentro de python mostrándolo en la consola y mandándolo a la firebase para que la app puedan leerlo y mostrarlo en forma de mensaje en la app. Primeramente observamos que el código de python va a inicializar la firebase con nuestros datos que fueron copiados del apartado de la firebase, importamos el pyrebase que es especifico de python para poder ocupar las funciones de lectura de la firebase y se pueda conectar correctamente con la firebase, y en el apartado de config pondremos todos nuestros datos de nuestra firebase los cuales estan en la configuran del proyecto de la firebase:

<img width="466" alt="Captura de Pantalla 2022-11-28 a la(s) 12 10 56" src="https://user-images.githubusercontent.com/118226099/204350036-18cc868a-4edf-42c3-ae6f-53d91222dbdb.png">

Observándose de esta forma:

<img width="635" alt="Captura de Pantalla 2022-11-28 a la(s) 12 12 13" src="https://user-images.githubusercontent.com/118226099/204350247-187bb930-c030-4fb7-86a1-8ec070fac262.png">

Copiando así los datos que aparecen en config, en el código de python en el mismo apartado de config:

<img width="910" alt="Captura de Pantalla 2022-11-27 a la(s) 22 46 59" src="https://user-images.githubusercontent.com/118226099/204196055-60730e5c-1dbd-4642-8069-7f159386de29.png">

Después inicializamos una variable para inicializarla la firebase con los datos que se ecuentran en config, y con la ayuda del .child se puede llamar el apartado de **"test"** de nuestra firebase haciendo que con el condicional primer condicional if se obtenga el valor del numero y siguiendo con el segundo condicional if pueda tomar en cuenta ese numero y compararlo si esque es mayor a 9, se imprimirá en la firebase en el campo usuario que el elemento es mayor a 9, en la app del celular en se mostrará en **"Usuario:"** ese mensaje y finalmente en el display se mostrará el guión

<img width="1060" alt="Captura de Pantalla 2022-11-27 a la(s) 22 51 11" src="https://user-images.githubusercontent.com/118226099/204196512-8e127db0-b1e1-4ed2-8f51-f9f2b3ae27bc.png">

Primeramente en tanto en la firebase como en la app no se mostrará el mensaje de el **"elemento es mayor a 9"** , debido a que aun no se estará corriendo el programa de python.

<img width="335" alt="Captura de Pantalla 2022-11-27 a la(s) 23 16 15" src="https://user-images.githubusercontent.com/118226099/204199374-655d0397-af72-436b-85bb-6b24969b9671.png">

<img width="335" alt="Captura de Pantalla 2022-11-27 a la(s) 23 16 39" src="https://user-images.githubusercontent.com/118226099/204199416-99d1c2a9-082d-4ebf-9b3f-0f83a3fbcf26.png">

Pero ya cuando le demos Ejecutar al script de python ya tanto en la firebase como en la app se mostrara el mensaje **"el elemento es mayor a 9"**

<img width="333" alt="Captura de Pantalla 2022-11-27 a la(s) 22 51 22" src="https://user-images.githubusercontent.com/118226099/204196542-aafcb2a7-4973-428d-9210-0e70ae10a8b4.png">

<img width="333" alt="Captura de Pantalla 2022-11-27 a la(s) 23 15 38" src="https://user-images.githubusercontent.com/118226099/204199277-0a8e9fd9-a582-4cd4-ba80-8cb7f6a9cb2f.png">

También es importante mencionar que todos los otros valores se van a estar leyendo de la firebase y escribiéndolos en la consola de python, gracias a que al final con los print de los users.key y users.val, se van a estar imprimiendo los datos completos de la firebase ya que no tenemos la condicional if como anteriormente la teníamos de que solo se iba a tomar la etiqueta de "numero" de la firebase.

<img width="732" alt="Captura de Pantalla 2022-11-27 a la(s) 23 31 48" src="https://user-images.githubusercontent.com/118226099/204201224-035c03ef-fcec-4da7-9e2e-a5e43762f8d9.png">

<img width="303" alt="Captura de Pantalla 2022-11-27 a la(s) 23 10 30" src="https://user-images.githubusercontent.com/118226099/204198688-68a6e672-4b60-4283-bb3d-369d602d85b9.png">

<img width="303" alt="Captura de Pantalla 2022-11-27 a la(s) 23 29 12" src="https://user-images.githubusercontent.com/118226099/204200937-66e2e723-d213-4822-bf0c-a170b67a20b6.png">

De otra forma cuando se tenga un número que sea menor a 9 y corramos el programa de python, no mandará ningún mensaje solo la lectura de los sensores aparecerá correctamente en la consola de python:

<img width="300" alt="Captura de Pantalla 2022-11-27 a la(s) 23 11 45" src="https://user-images.githubusercontent.com/118226099/204198848-a3719bc3-50ab-4624-ae12-216d686b7d6b.png">

<img width="290" alt="Captura de Pantalla 2022-11-27 a la(s) 23 12 07" src="https://user-images.githubusercontent.com/118226099/204198890-ab023630-68b3-4f42-b063-10ae0046a229.png">

