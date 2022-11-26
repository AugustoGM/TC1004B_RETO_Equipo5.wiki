
Para implementar el sensor MQ5 (Gas) fue necesario encontrar y basarnos en una imagen para lograr conectar el sensor con la placa. Por lo cual nos hemos guiado de la siguiente imagen. 


![Captura de pantalla (4256)](https://user-images.githubusercontent.com/103065341/204063170-08ceec1a-79fa-482d-9ec3-3eb4d4849d85.png)

Cómo podemos observar, ocuparemos 3 jumpers, uno para la salida analógica, otro para comunicar con tierra (ground) y otro para comunicar con voltaje (volt); en esta imagen el jumper de la salida analógica va con el IO4, en nuestro caso lo hemos conectado en el GIOP39.
Ya que hemos colocado nuestro sensor en la protoboard y hemos hecho las conexiones pertinentes con la ESP32, nos debería de quedar lo siguiente...


![image](https://user-images.githubusercontent.com/103065341/204063984-44b0ef38-0328-4c97-beeb-0968820cb380.png)


Dentro de estas fotos, logramos apreciar los cables conectados a voltaje y tierra que están comunicados con la placa, además del jumper de salida analógica el cual se encuentra en su respectivo pin del sensor MQ5.
Ahora bien, para lograr un adecuado funcionamiento del sensor acorde a los requerimientos solicitados en el reto, investigamos que gases medía este sensor con exactitud. Principalmente el MQ5 detecta el gas natural, por lo que juntamos de igual forma un encendedor casero para realizar pruebas.

Ahora bien, una vez explicada la parte de las conexiones, pasaremos al código que utilizamos para el funcionamiento del sensor de gas; primeramente veamos la parte de arduino.




