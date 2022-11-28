Para implementar el sensor MQ5 (Gas) fue necesario encontrar y basarnos en una imagen para lograr conectar el sensor con la placa. Por lo cual nos hemos guiado de la siguiente imagen.

![image](https://user-images.githubusercontent.com/103065341/204157607-e81d9ee5-4e7b-41a1-bfb0-be2253ff1e6c.png)

En ella, observamos que el sensor cuenta con 4 pines, uno de tierra (Gnd), de voltaje y dos salidas (Trig y Echo). En nuestro modelo, hemos conectado los pines de salida a los pines de la ESP32 DIOP2 (Echo) y a GIOP0 (Trig). Con ello, hicimos uso de 4 jumpers, quedando ya conectado de la siguiente forma...

![image](https://user-images.githubusercontent.com/103065341/204162500-3c77ab5a-deef-4b93-abd3-b700d07d045f.png)

![image](https://user-images.githubusercontent.com/103065341/204337985-9c00b087-14aa-4f07-a884-3e6e14ac6fac.png)

Con esto, ya se encuentran conectados los pines del sensor a tierra, voltaje y a sus debidos pinouts en la ESP32, ya estamos listos para implementar el código en Arduino. Antes de revisar la parte de código, desde arduino debemos instalar una biblioteca adicional para el correcto funcionamiento de nuestro sensor ultrasónico. 

![23696ecf-b002-4979-bb0e-ff016d2812dc (2)](https://user-images.githubusercontent.com/103065341/204164519-c0289259-fe74-4ef1-a1d7-9f49ed955306.jpg)


Esta biblioteca permite captar información de mejor manera en ciertos sensores que miden distancias considerables (en este caso el ultrasonico) ademas de brindar funciones de utilidad.

Ahora sí, veamos el código en Arduino correspondiente a la parte de este sensor.

![Captura de pantalla (4264)](https://user-images.githubusercontent.com/103065341/204173993-729f3325-4299-40ff-b140-5879420fc3e9.png)

En esta parte, se definen cómo variables int los pines en los que están conectados las salidad Trig y Echo a la ESP32, además se crea un objeto NewPing llamado sonar que recibe a ambos pins.

![Captura de pantalla (4266)](https://user-images.githubusercontent.com/103065341/204178132-463ac29b-3823-4a14-a052-c8adc8fd0ce5.png)

Ahora, en las siguientes lieas de código, primero en una variable tipo float llamada distancia se guarda el resultado de la función ping_cm llamada a traves del objeto de NewPing sonar. Se hace un delay de un segundo y por último se utiliza un if que comprueba si la  distancia es mayor a 400 o menor a dos, el valor de distancia pasará a ser -1 (tratandose de Out of range o fuera de rango).

![Captura de pantalla (4268)](https://user-images.githubusercontent.com/103065341/204183931-df63dcab-dc4f-4bb5-9986-ec896af78b9e.png)

Finalmente este bloque de instrucciones en donde tenemos un condicional (if - else) nos sirve para mandar lo que mida el sensor a la dirección 'test' en la base de datos de firebase, mandando la variable de 'distancia' que hemos creado antes. Si lo logra subir, nos mandará la dirección a la cual se ha mandado lo que midió el sensor y el tipo de dato que se ha enviado (en este caso es float).


![image](https://user-images.githubusercontent.com/103065341/204338160-795106e6-a118-4fb8-99a2-55b0273b6bcf.png)


Una vez que corramos nuestro programa, y que hagamos las pruebas pertinentes poniendo cualquier objeto enfrente de nuestro sensor a la distancia que queramos que mida, de Arduino se subirán estos datos a test en firebase, y observaremos lo siguiente...

![image](https://user-images.githubusercontent.com/103065341/204202980-fdd99671-45c6-4a73-be50-79707cf72381.png)

Lo que modificaremos en el bloque de código de app inventor para obtener el valor de distancia que se ha subido a la firebase y mostrarlo en la app fue lo siguiente...

![image](https://user-images.githubusercontent.com/103065341/204204363-9bdc4d9d-7ee6-49bc-b5be-e5e14261e0c5.png)

Cómo se puede observar, en dicho bucle, tenemos un else if que servirá para la distancia medida en centimetors; se obtendrá el tag de la variable tipo int que hemos nombrado en firebase "distancia" que guarda el valor que ya se encuentra subido en la base de datos. Entonces, mediante un set, establece dicho valor de gas en la label de texto correspondiente a gas en la aplicación.

Finalmente, escanearemos desde nuestro celular el código de App Inventor y veremos los resultados.

![image](https://user-images.githubusercontent.com/103065341/204184370-3d6bacdb-ea4d-4bc8-b85e-1773d0813ab0.png)
