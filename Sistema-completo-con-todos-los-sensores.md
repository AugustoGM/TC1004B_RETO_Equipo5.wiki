## SISTEMA COMPLETO
Ya hemos descrito antes de forma individual los sensores que hemos implementado para este reto, sin embargo vale la pena rescatar cuestiones de codificación en arduino y conexiones con la protoboard. 

El sistema ya con los sensores de gas, movimiento, distancia y temperatura (además del display de 7 segmentos) se vería de la siguiente forma...
 // foto sistema completo

Con esto, logramos aprender lo básico en el uso de este tipo de sensores y cómo poder conectarlos a una placa ESP32, el uso de jumpers y sobre todo la importancia de los pines tanto de los sensores cómo de la placa. 

Fue también importante guiarnos de la imagen de los pinouts de la ESP32, donde pudimos ubicar aquellos que fueran de salida y nos sirviera para conectarlos a los pines de salida de los sensores. 

![image](https://user-images.githubusercontent.com/103065341/204218398-27e56cfa-4b89-4c28-916b-2629a92dea67.png)


## INCONVENIENTES A LO LARGO DEL RETO
Cómo contratiempos podríamos rescatar el cambio de sensores, puesto que no nos decídiamos entre usar el sensor de flama o el de movimiento, realizando para ambos casos las respectivas pruebas y conexiones con la ESP32 y la base de datos. Sin embargo, cómo se puede observar en este reporte decidimos quedarnos con el de movimiento dados los extraños registros que arrojaba el sensor de flama.

CURIOSIDADES

CONCLUSIONES