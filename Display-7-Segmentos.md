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
