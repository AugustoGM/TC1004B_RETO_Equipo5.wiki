Para la realización de la primera actividad del reto, tuvimos como primera instancia el
desarrollo del sistema para poder hacer las conexiones pertinentes con los cables dupont;
utilizando macho macho para las conexiones dentro de la protoboard y las conexiones macho
hembra para la ESP32, las cuales después cambiamos por macho macho ya qué lo
conectamos directamente a la protoboard y así se pudieran mandar con el sensor de
temperatura los datos pertinentes a la Firebase de un miembro del equipo y poder observarlos
y analizarlos para identificar si se estan mandando correctamente.
Además de poder emplear correctamente las conexiones pertinentes para qué la ESP32 con
ayuda de el sensor de temperatura pudiera mandar correctamente los datos con el código de
arduino y de esta forma se agregaran las 3 variables de temperatura en Celsius, Farenheit y la
humedad a nuestra base de datos de Firebase. Adicionalmente se continuará con los cambios
al código en arduino para qué de esta forma el código no imprima números random, si no qué
imprima los números qué se van captando con el sensor de temperatura y de esta manera se
definirían las 3 variables qué vamos a utilizar y con ello finalmente se arrojan los valores qué
el sensor de temperatura está captando hacia agregarlos a la base de datos.

Para la realización de este primer sensor ocupamos los siguientes materiales:
Sensor DHT11 Humedad y temperatura.
Protoboard
Resistencias
Jumpers macho-macho y macho-hembra
Placa ESP32 WROM

<img width="387" alt="Captura de Pantalla 2022-11-18 a la(s) 13 28 25" src="https://user-images.githubusercontent.com/118226099/202786676-d1a1b9f8-7ddf-402e-8c19-31ade56bd674.png"> 



Cómo ya hemos realizado con anterioridad, mediante el IDE arduino hemos implementado prácticas a nuestra placa ESP32; simplemente con conectarla a la laptop mediante un cable.
Esta vez, para lograr conectar nuestro sensor DHT 11, necesitamos utilizar la protoboard para lograr que se conecte con la ESP32. 
Para ello, nos basamos en la siguiente imagen proporcionada por el profesor:

<img width="242" alt="Captura de Pantalla 2022-11-18 a la(s) 13 29 48" src="https://user-images.githubusercontent.com/118226099/202786913-7241334e-fd9d-4210-8550-22ba45494238.png">

Donde podemos observar la placa conectada al sensor mediante una resistencia y cables jumpers colocados en la protoboard y la placa ESP32. De modo que el sensor DHT11 que compramos es un poco diferente al del profesor; adjuntando la imagen en la que nos basamos para conectarla correctamente en la protoboard. 

<img width="390" alt="Captura de Pantalla 2022-11-18 a la(s) 13 30 55" src="https://user-images.githubusercontent.com/118226099/202787063-3b833f96-f100-4664-b339-ba22941e9081.png">

Una vez colocado el sensor; podemos proseguir con los jumpers macho-hembra; estos nos ayudarán a conectar la placa con el sensor (claro, colocados tanto en la placa cómo en la protoboard). En el caso de nuestra placa, tres jumpers fueron conectados en los GPIO 3U3, 6ND y P4, los cuales identificamos en el pineout de nuestro modelo de ESP32. 
Además del uso de una resistencia, que nos ayudará a alterar o modificar el paso de la corriente en estos dos componentes. Finalmente ocupamos también dos jumpers macho-macho conectados junto a los jumpers macho-hembra que están conectados a la placa; observando en la protoboard del lado negativo un jumper macho-macho y un jumper macho-hembra que viene de la placa; lo mismo del lado positivo. Observando también cerca del sensor los jumpers macho-macho antes mencionados y uno de ellos siendo el último macho-hembra que viene de la placa.

Una vez implementada de forma correcta la práctica, nos dimos cuenta que podíamos colocar la placa ESP32 dentro de la protoboard, y así cambiar los jumpers macho-hembra existentes por macho-macho.

<img width="620" alt="Captura de Pantalla 2022-11-18 a la(s) 13 31 33" src="https://user-images.githubusercontent.com/118226099/202787246-7a7cfbb5-4739-444b-9937-72f445404be4.png">

Con ello pasaremos a explicar lo que se fue modificando en el código de Arduino
En las primeras líneas de código se incluyen las diferentes librerías necesarias para el funcionamiento, además, se definen usuarios para indicar la cuenta con la que se está registrada la base de datos y la cuenta del usuario que ya está registrado en dicha base. También se configura la red y los datos necesarios para conectarse a la base.

<img width="586" alt="Captura de Pantalla 2022-11-18 a la(s) 13 34 24" src="https://user-images.githubusercontent.com/118226099/202787633-ecdb6201-7d9b-48d9-901f-3f8387f30fb6.png"> <img width="586" alt="Captura de Pantalla 2022-11-18 a la(s) 13 34 24" src="https://user-images.githubusercontent.com/118226099/202787697-cede33e4-7e07-40a0-9ee0-eced20eb15e7.png">

La primera función de tipo void llamada setup se encarga de hacer la conexión a la red anteriormente indicada. Siguiendo diferentes instrucciones dependiendo si se logró o no la conexión, además, despliega información sobre el estado en el que se encuentra la conexión, la cual se puede visualizar en la consola, para esto se ocupan funciones dadas por librerías como wiFi, donde disconnect nos muestra justamente si se está desconectado de la red.

<img width="500" alt="Captura de Pantalla 2022-11-18 a la(s) 13 36 28" src="https://user-images.githubusercontent.com/118226099/202788026-391415ad-0a43-4247-bad3-5c4c280e8924.png"> 

<img width="430" alt="Captura de Pantalla 2022-11-18 a la(s) 13 38 26" src="https://user-images.githubusercontent.com/118226099/202788316-ecb87489-4324-4147-bd46-cffe821ad893.png"> 

<img width="500" alt="Captura de Pantalla 2022-11-18 a la(s) 13 38 46" src="https://user-images.githubusercontent.com/118226099/202788376-38da4d55-4bfe-4f10-b515-2f0d9603b3eb.png">

La segunda función llamada loop, se encarga de enviar un mensaje a la base de datos registrada, en este caso se enviará la humedad relativa y la temperatura tanto en grados Celsius como Fahrenheit. Para lograr esto se requiere de la librería DHT sensor, ya que con ayuda de una variable y diversas funciones dadas por dicha librería, el sensor conectado a la ESP32 puede captar los datos, dentro de dichas funciones podemos destacar aquellas que se encargan de dar lectura como readHumidity y readTemperature o los que se encargan de dar como valor de salida el índice de calor, además, aquellas que se manejan en temperatura, pueden variar en su tipo de unidad dependiendo de los valores de entrada que demos.

<img width="675" alt="Captura de Pantalla 2022-11-18 a la(s) 13 41 01" src="https://user-images.githubusercontent.com/118226099/202788723-df0e0aec-8bb7-42f4-b0ae-3b768817f50f.png">
<img width="590" alt="Captura de Pantalla 2022-11-18 a la(s) 13 42 16" src="https://user-images.githubusercontent.com/118226099/202788912-2c3a21ef-df02-4ac7-9722-ba6718f904ed.png">


También dependiendo de los valores obtenidos se pueden obtener mensajes en la consola, por ejemplo, si se da algún error. Gracias al condicional de if que usamos con la función respectiva de Firebase.RDTB.setFloat se pudieron mandar correctamente las variables de hic, hif y humidity que corresponden a las 3 variables que vamos a estar mandando a la firebase de la detección del sensor de temperatura. Además de que pusimos el "test" para mandarlo a ese apartado de la firebase y poniendo las etiquetas pertinentes para cada una de las 3 variables: 

<img width="569" alt="Captura de Pantalla 2022-11-28 a la(s) 2 56 23" src="https://user-images.githubusercontent.com/118226099/204235330-14bd3db0-8b09-48a7-b2fe-3592fd12afab.png">

Con ello también tenemos que conectar estos datos que se estan mandando a la firebase para que también la app los pueda leer y escribir correctamente dentro de la app, es por ello que con los siguientes bloques los cuales se explicaron más a detalle en el apartado de App Invento, pudimos obtener gracias al get Tag el valor de la etiqueta de temperatura(C), temperatura(F) y humedad; las cuales estas etiquetas de color rosa deben tener el mismo nombre de como las tenemos en la firebase para que así pueda leer el dato que se esta mandando a la firebase:

<img width="437" alt="Captura de Pantalla 2022-11-28 a la(s) 2 59 14" src="https://user-images.githubusercontent.com/118226099/204235964-c8e8c3da-60ac-461a-b1f3-bb4a3def46e0.png">

Por lo que al final podemos ver en nuestra firebase que se muestran los datos en tiempo real de estas primeras dos variables, las cuales también en conjunto tenemos la temperatura dada en Farenheit y en Celsius y la Humedad, junto con los datos que los demás sensores están capturando, además de que también se estan escribiendo en nuestra aplicación gracias a que se estan leyendo los mismos datos de la firebase y escribiéndolos con un set al label y un getValue para poner esos datos en el label correspondiente de cada variable. 

![image](https://user-images.githubusercontent.com/118226099/204203933-73f83a55-1399-416a-bbec-67d755e6e156.png)

<img width="349" alt="Captura de Pantalla 2022-11-28 a la(s) 3 01 48" src="https://user-images.githubusercontent.com/118226099/204236473-84f5ca25-d992-4049-ad0c-047c8fa4ea80.png">

Partiendo de un código base se realizaron diferentes cambios para que pudiera funcionar correctamente la conexión con el esp32 y también con los datos de la firebase para que se pudieran capturar correctamente. Los primeros cambios que se hicieron fueron en el inicio del código para adaptar los valores a los del equipo, es decir, agregar la conexión a internet, el usuario, el api Key y el enlace de la base de datos, también se agregó la librería DHT sensor y se definió la variable necesaria para el funcionamiento del sensor.
Los siguientes cambios fueron realizados en la función loop, donde se enviaba el valor del contador y de un número float a la base de datos, mientras que con los cambios se daban los valores obtenidos de temperatura en cada unidad y de la humedad relativa. Para obtener dichos valores se crearon las variables correspondientes, que llamaban a funciones como read o computeHeatIndex.
Y se agregaron en las diferentes sentencias condicionales, donde también se indica el mensaje con el que se identificarán en la base de datos. 