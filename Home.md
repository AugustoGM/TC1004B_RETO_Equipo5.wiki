Welcome to the TC1004B_RETO_Equipo5 wiki!

## **Introducción del reto**

Para empezar con el reto, definimos que se necesitan primeramente que empezamos con la actividad 1 del reto la cual fue le conectar el sensor de temperatura a la ESP32 y poder mandar estos datos a la firebase así como la implementación correcta de la conexión de la ESP32 a la firebase con el código de Arduino para mandar estos datos. También implementamos más sensores que fueron: gas, ultrasónico y movimiento para que también se mandaran los datos que los sensores fueran detectando, de otra manera creamos una app en la MIT App inventor que también pudiera leer todos los datos de los sensores que se están mandando a la firebase y por último la implementación de un código de python el cual también leyera y escribiera en la consola de python los datos de los sensores; añadiendo un condicional en el programa de python el cual mandará un mensaje al campo de usuario en la firebase de que el número que ingresará el usuario si es mayor a 9 se mandará el mensaje de "el elemento es mayor a 9". Con ello concluimos con las especificaciones del reto y todas las funcionalidades que debe tener el proyecto, a continuación se muestran las especificaciones del reto.

## **Especificaciones del reto**

* **Base de datos en Firebase:**
 La base de datos está completa con los 5 elementos a leer y escribir. Tiene acceso para usuarios anónimos y permite usar un api token, para accesar a los elementos en tiempo real.

* **Firebase y Python:**
El programa puede leer y escribir datos a la base de datos en tiempo real. Cuando el elemento numero es mayor a 9, cambia el campo usuario por “elemento mayor a 9”.

* **Firebase y Arduino IDE:**
Se envían los datos de 5 variables físicas a la base de datos en Firebase y se actualiza correctamente el valor del display de siete segmentos acorde al valor del campo numero.

* **Firebase y AppInventor:** 
 Desarrolla una aplicación para teléfono movil en la que se pueda observar la información de 5 variables físicas en la base datos de Firebase y que además agrega dos campos, uno llamado usuario y otro llamadonumero.

* **Reporte en github:**
  Desarrolla un reporte paso a paso de los códigos empleados, conexiones realizadas y configuraciones de cada uno de sus equipos y plataformas
