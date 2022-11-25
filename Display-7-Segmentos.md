Ahora se tiene como primera instancia el conectar el display de 7 segmentos a la protoboard, por lo que primeramente se utilizaron las siguientes conexiones tomando como base el siguiente diagrama el cual indicaba correctamente donde se iba a conectar cada pin para formar el número correctamente donde se iba a conectar cada uno de los jumpers, así como también el conectar correctamente la tierra al display: 

<img width="802" alt="Captura de Pantalla 2022-11-25 a la(s) 16 35 10" src="https://user-images.githubusercontent.com/118226099/204060642-10690aa4-665b-47af-97c8-f2686cd44f06.png">

Con lo que pudimos correctamente hacer las conexiones pertinentes con la protoboard, las cuales se pueden observar en la siguiente fotografía, por lo cual posteriormente a eso tuvimos un código base para Arduino el cual contenía los números expresados en 0 y 1 para poder mostrar correctamente lo que iba a prender nuestro display





En este apartado se observan los números del 1 al 9 representados con 0 y 1 que son las letras que se van a encender dependiendo del diagrama para formar el número, también un 10 ya que a partir de este número en adelante se mandará un guión debido a que es un requisito que nos pide para cumplir con toda la funcionalidad del display, después se realizo que se pudieran leer los datos de la firebase de esta forma con la app inventor se inserta el dígito y el nombre del usuario y esto mismo se enviará a la firebase donde el esp32 lo leerá y lo mandará al display con el siguiente apartado de código:




Una cosa importante de este apartado fue que como siempre el dígito que el usuario inserte en la app inventor será un string, en este caso en el código de Arduino tuvimos que hacer que ese string que se toma de la base de firebase y lo convierte a int para que sea un número que se pueda posteriormente mostrar correctamente en el display de esta forma:





También se muestra en otro caso el guión si esque el dígito que se inserta es mayor a 9, y se ve de esta forma representado en el display:



Por último se ocupo de un código base para conectar este dígito que se inserta con el programa de Python haciendo que Python pueda mandar un mensaje a la app Inventor que se va a mostrar en la aplicación, el cual indicara que el número es mayor a 9 y de otra forma si esque el número es menor que 9, se leerá correctamente dentro de python mostrándolo en la consola y también mandándolo a python para que así también el ESP32 lo pueda leer de la base de datos:



