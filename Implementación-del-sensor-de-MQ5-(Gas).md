
Para implementar el sensor MQ5 (Gas) fue necesario encontrar y basarnos en una imagen para lograr conectar el sensor con la placa. Por lo cual nos hemos guiado de la siguiente imagen. 


![Captura de pantalla (4256)](https://user-images.githubusercontent.com/103065341/204063170-08ceec1a-79fa-482d-9ec3-3eb4d4849d85.png)

Cómo podemos observar, ocuparemos 3 jumpers, uno para la salida analógica, otro para comunicar con tierra (ground) y otro para comunicar con voltaje (volt); en esta imagen el jumper de la salida analógica va con el IO4, en nuestro caso lo hemos conectado en el GIOP39. Cabe señalar que este sensor cuenta con dos diferentes salidas, cómo ya se mencionó está la análoga y también la digital, en este solo hemos conectado el pin de la salida análoga ya que la salida digital únicamente lee 0 y 1 (podría decirse que true y false) y la análoga números enteros, en este caso cómo estamos imprimiendo la detección de gas en partes por millón, optamos por la salida análoga.

Ya que hemos colocado nuestro sensor en la protoboard y hemos hecho las conexiones pertinentes con la ESP32, nos debería de quedar lo siguiente...


![image](https://user-images.githubusercontent.com/103065341/204063984-44b0ef38-0328-4c97-beeb-0968820cb380.png)


Dentro de estas fotos, logramos apreciar los cables conectados a voltaje y tierra que están comunicados con la placa, además del jumper de salida analógica el cual se encuentra en su respectivo pin del sensor MQ5.
Ahora bien, para lograr un adecuado funcionamiento del sensor acorde a los requerimientos solicitados en el reto, investigamos que gases medía este sensor con exactitud. Principalmente el MQ5 detecta el gas natural, por lo que juntamos de igual forma un encendedor casero para realizar pruebas.

![image](https://user-images.githubusercontent.com/103065341/204363372-f41a0aba-7faa-4105-99e8-b60ce22c210b.png)

![image](https://user-images.githubusercontent.com/103065341/204363419-ab062bec-9003-4e62-b630-e74ba7bad992.png)


Para hacer que nuestro sensor funcione de manera correcta, buscamos de igual manera un código que se adecuara a lo que buscábamos modelar; en este link encontramos un código tanto para la salida digital cómo para la análoga.
https://www.luisllamas.es/arduino-detector-gas-mq/ 

Ahora bien, una vez explicada la parte de las conexiones, pasaremos al código que utilizamos para el funcionamiento del sensor de gas; primeramente veamos la parte de arduino.

![Captura de pantalla (4258)](https://user-images.githubusercontent.com/103065341/204119889-3f378381-42d8-4d33-b582-728bc1a2731b.png)

Primeramente se definirá una variable que guardará el pin en el que se encuentra conectada la salida analógica, en la imagen podemos observar que se encuentra comentada la variable para la salida digital, sin embargo no hacemos uso de la misma. 

![Captura de pantalla (4260)](https://user-images.githubusercontent.com/103065341/204120424-c76c7475-b8d3-4b19-aa94-7b385ef8226b.png)

En esta linea de código guardaremos en una variable de tipo int denominada cómo gas; el resultado de la función analogRead() que recibe cómo parámetro el pin de  la salida análoga que hemos guardado antes. Además de un delay de un segundo.

![Captura de pantalla (4262)](https://user-images.githubusercontent.com/103065341/204122843-4c946808-539d-42d2-acd2-5948b0823167.png)

Finalmente este bloque de instrucciones en donde tenemos un condicional (if - else) nos sirve para mandar lo que detecte el sensor a la dirección 'test' en la base de datos de firebase, mandando la variable de 'gas' que hemos creado antes. Si lo logra subir, nos mandará la dirección a la cual se ha mandado lo que detectó el sensor y el tipo de dato que se ha enviado (en este caso es int).

Una vez que corramos nuestro programa, y que hagamos las pruebas pertinentes con un encendedor de cocina casero (detectando gas natural); de Arduino se subirán estos datos a test en firebase, y observaremos lo siguiente...

![image](https://user-images.githubusercontent.com/103065341/204204238-5608f21d-bd6c-45cf-83de-f9b8fb847216.png)


Lo que modificaremos en el bloque de código de app inventor para obtener el valor de gas que se ha subido a la firebase y mostrarlo en la app fue lo siguiente...

![image](https://user-images.githubusercontent.com/103065341/204204309-a923f2a3-6514-4ce2-84f9-0f8ad828feee.png)

Cómo se puede observar, en dicho bucle, tenemos un else if que servirá para el gas; se obtendrá el tag de la variable tipo int que hemos nombrado en firebase "gas" que guarda el valor que ya se encuentra subido en la base de datos. Entonces, mediante un set, establece dicho valor de gas en la label de texto correspondiente a gas en la aplicación.

Finalmente, escanearemos desde nuestro celular el código de App Inventor y veremos los resultados.

![image](https://user-images.githubusercontent.com/103065341/204182361-f79c4511-d391-4ad8-8843-a71829fb9295.png)

