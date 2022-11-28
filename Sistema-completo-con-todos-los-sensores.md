## SISTEMA COMPLETO
Ya hemos descrito antes de forma individual los sensores que hemos implementado para este reto, sin embargo vale la pena rescatar cuestiones de codificación en arduino y conexiones con la protoboard. 

El sistema ya con los sensores de gas, movimiento, distancia y temperatura (además del display de 7 segmentos) se vería de la siguiente forma...

![image](https://user-images.githubusercontent.com/103065341/204363856-49bcbf73-14df-4d3e-a421-c96746b30f28.png)

![image](https://user-images.githubusercontent.com/103065341/204364118-f2ce4ad3-0d79-4c0d-a7c9-d708ee7b785c.png)

![image](https://user-images.githubusercontent.com/103065341/204364303-1199fd1e-3044-4f9c-9e8f-989e23216ff5.png)

Con esto, logramos aprender lo básico en el uso de este tipo de sensores y cómo poder conectarlos a una placa ESP32, el uso de jumpers y sobre todo la importancia de los pines tanto de los sensores cómo de la placa. 

Fue también importante guiarnos de la imagen de los pinouts de la ESP32, donde pudimos ubicar aquellos que fueran de salida y nos sirviera para conectarlos a los pines de salida de los sensores. 


![image](https://user-images.githubusercontent.com/103065341/204218398-27e56cfa-4b89-4c28-916b-2629a92dea67.png)

En cuanto al código en Arduino, primeramente fue importante instalar las bibliotecas correspondientes para lograr el adecuado funcionamiento del código, tanto para lograr conectar Arduino con nuestra ESP32 hasta para las funciones adiciones de algunos de los sensores; cabe destacar tamvién la instalación de la biblioteca para configurar la conexión a la red del Tec. 

Además de la correcta implementación de los sensores dentro de Arduino, para poder guardar lo que medían en variables y así subirlas a la base de datos en firebase. 

## CONCLUSIONES
Mediante la elaboración de este reto pudimos aprender sobre el uso de sensores que miden cantidades físicas, el cómo conectarlos mediante el uso de jumpers y cómo poder relacionar y entender los diferentes pins con los que cuenta cada uno de ellos, tanto ground cómo voltaje y las salidas tanto análogas cómo digitales.

Además, pudimos codificar e implementar correctamente en Arduino los sensores y las conexiones tanto a la base de datos cómo a la red. Modificando a nuestros datos de conexión (usuario y contraseña) tanto de red cómo de firebase (aquí rescatamos el APIKEY, DATABASE URL). Dándonos cuenta que a diferencia de usar la red de nuestros teléfonos, la red empresarial del Tec permite una mejor respuesta en tiempo por parte de la ejecución del código y la subida de las medidas.

Finalmente el uso de App Inventor nos permitió jugar con la interfaz y determinar los sensores a ocupar, codificando en bloque el cómo subir a la aplicación los datos que se encuentran en firebase, además de la implementación del código para el sensor, en el cual los bloques nos permiten subir a la base de datos dos variables para el nombre y dígito (que posteriormente se mostrarán en la base de datos, aplicación y display de 7 segmentos).
Por lo cual, podemos decir que este reto englobó diversos conocimientos tanto del área de robótica cómo de programación.
