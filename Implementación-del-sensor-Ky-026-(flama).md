Empezaremos con la implementación del sensor de flama, el cual va a tener como objetivo el arrojar un valor de 0 si esque no se detecta fuego y arrojará un 1 si esque si esta detectando el fuego. Las conexiones pertinentes fueron de voltaje el cable morado, tierra el cable negro y por último el digital OUTPUT que se conecto al pin 15 para que lo que detecta el sensor lo mande a la ESP32 y las conexiones ya con el ESP32 quedaron de la siguiente forma haciendo que fuera el único sensor que no se conecta con la protoboard ya que haremos pruebas con fuego y será más fácil la manipulación


Con ello observamos que las conexiones se hicieron adecuadamente, con lo que pasaremos al código de Arduino el cual tuvimos principalmente pusimos los pines que conectamos al inicio para que el código de Arduino los pudiera detectar correctamente y también para saber el estado de lo que recibe el sensor que comienza en ser LOW:

<img width="298" alt="Captura de Pantalla 2022-11-27 a la(s) 13 37 06" src="https://user-images.githubusercontent.com/118226099/204155983-3eac9d1b-844a-4254-a36f-b85fed89a1dd.png">

Después, pudimos implementar un código base el cual lo sacamos de la siguiente liga:
El cual fuimos ajustándolo a nuestras necesidades dependiendo de lo que queríamos que saliera y recibiera el sensor, por eso en que en este código implementado pequeño observamos que se va a estar leyendo el sensor de flama, teniendo con el advise = 1 que pueda mandar esto a la base de datos si esque la flama esta activa, y un advise = 0 que mande cada que no detecte una flama:



Finalmente esto se implemento para la base de datos con las demás variables, la cual se pudiera estar observando en la firebase que arrojará estos valores booleanos de 1 y 0 dependiendo de la detección que este teniendo en ese momento el sensor de flama, observándosela de la forma siguiente ya con la prueba que se observa con un encendedor el cual estará arrojando el 1 de que detecta la flama del encendedor: