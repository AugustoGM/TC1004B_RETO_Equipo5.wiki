Por último se ocupo de un código base para conectar este dígito que se lee de la base de datos firebase haciendo que Python pueda mandar un mensaje a la firebase en el campo de "usuario" que se va a mostrar en la aplicación tambíen en el apartado de usuario , el cual indicara que el número es mayor a 9 y se leerá correctamente dentro de python mostrándolo en la consola y mandándolo a la firebase para que la app puedan leerlo y mostrarlo en forma de mensaje en la app. Primeramente observamos que el código de python va a inicializar la firebase con nuestros datos que fueron copiados del apartado de la firebase, importamos el pyrebase que es especifico de python para poder ocupar las funciones de lectura de la firebase y se pueda conectar correctamente con la firebase, y en el apartado de config pondremos todos nuestros datos de nuestra firebase los cuales estan en la configuran del proyecto de la firebase:

<img width="466" alt="Captura de Pantalla 2022-11-28 a la(s) 12 10 56" src="https://user-images.githubusercontent.com/118226099/204350036-18cc868a-4edf-42c3-ae6f-53d91222dbdb.png">

Observándose de esta forma:

<img width="635" alt="Captura de Pantalla 2022-11-28 a la(s) 12 12 13" src="https://user-images.githubusercontent.com/118226099/204350247-187bb930-c030-4fb7-86a1-8ec070fac262.png">

Copiando así los datos que aparecen en config, en el código de python en el mismo apartado de config:

<img width="1151" alt="Captura de Pantalla 2022-11-28 a la(s) 13 43 36" src="https://user-images.githubusercontent.com/118226099/204366702-064b36df-8148-4534-bf3d-0a09009fee94.png">

Después inicializamos una variable para inicializarla la firebase con los datos que se ecuentran en config, y con la ayuda del .child se puede llamar el apartado de **"test"** de nuestra firebase haciendo que con el condicional primer condicional if se obtenga el valor del numero y siguiendo con el segundo condicional if pueda tomar en cuenta ese numero y compararlo si esque es mayor a 9, se imprimirá en la firebase en el campo usuario que el elemento es mayor a 9, en la app del celular en se mostrará en **"Usuario:"** ese mensaje.

<img width="1121" alt="Captura de Pantalla 2022-11-28 a la(s) 13 46 54" src="https://user-images.githubusercontent.com/118226099/204367258-df706afc-1664-4149-8a82-d588fd0f06ac.png">

Primeramente en tanto en la firebase como en la app no se mostrará el mensaje de el **"elemento es mayor a 9"** , debido a que aun no se estará corriendo el programa de python.

<img width="335" alt="Captura de Pantalla 2022-11-27 a la(s) 23 16 15" src="https://user-images.githubusercontent.com/118226099/204199374-655d0397-af72-436b-85bb-6b24969b9671.png">

<img width="335" alt="Captura de Pantalla 2022-11-27 a la(s) 23 16 39" src="https://user-images.githubusercontent.com/118226099/204199416-99d1c2a9-082d-4ebf-9b3f-0f83a3fbcf26.png">

Pero ya cuando le demos Ejecutar al script de python ya tanto en la firebase como en la app se mostrara el mensaje **"el elemento es mayor a 9"**

<img width="333" alt="Captura de Pantalla 2022-11-27 a la(s) 22 51 22" src="https://user-images.githubusercontent.com/118226099/204196542-aafcb2a7-4973-428d-9210-0e70ae10a8b4.png">

<img width="333" alt="Captura de Pantalla 2022-11-27 a la(s) 23 15 38" src="https://user-images.githubusercontent.com/118226099/204199277-0a8e9fd9-a582-4cd4-ba80-8cb7f6a9cb2f.png">

También es importante mencionar que todos los otros valores se van a estar leyendo de la firebase y escribiéndolos en la consola de python, gracias a que al final con los print de los users.key para las etiquetas de los nombres de las variables y users.val para los valores de los datos que captan los sensores en la firebase, se van a estar imprimiendo los datos completos de la firebase como se muestra igual que la firebase.

<img width="689" alt="Captura de Pantalla 2022-11-28 a la(s) 13 53 09" src="https://user-images.githubusercontent.com/118226099/204368330-f7be5150-eaef-4348-963a-b0b34f4bf33d.png">

<img width="303" alt="Captura de Pantalla 2022-11-27 a la(s) 23 10 30" src="https://user-images.githubusercontent.com/118226099/204198688-68a6e672-4b60-4283-bb3d-369d602d85b9.png">

<img width="303" alt="Captura de Pantalla 2022-11-27 a la(s) 23 29 12" src="https://user-images.githubusercontent.com/118226099/204200937-66e2e723-d213-4822-bf0c-a170b67a20b6.png">

De otra forma cuando se tenga un número que sea menor a 9 y corramos el programa de python, no mandará ningún mensaje solo la lectura de los sensores aparecerá correctamente en la consola de python:

<img width="300" alt="Captura de Pantalla 2022-11-27 a la(s) 23 11 45" src="https://user-images.githubusercontent.com/118226099/204198848-a3719bc3-50ab-4624-ae12-216d686b7d6b.png">

<img width="290" alt="Captura de Pantalla 2022-11-27 a la(s) 23 12 07" src="https://user-images.githubusercontent.com/118226099/204198890-ab023630-68b3-4f42-b063-10ae0046a229.png">
