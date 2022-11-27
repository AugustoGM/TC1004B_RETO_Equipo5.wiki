# Modificar Arduino para agregar nuestra placa ESP32

Una vez que hemos descargado el IDE de Arduino; nosotros trabajamos con la ... Debemos colocarnos en la pestaña de "Archivo / preferencias" para poder agregar la placa. Ahí, notaremos una sección llamada "Gestor de URLs Adicionales de Tarjetas"; ahí añadiremos la siguiente liga para agregar la ESP32: https://raw.githubusercontent.com/espressif/arduino-esp32/gh-pages/package_esp32_index.json

![Captura de pantalla (4243)](https://user-images.githubusercontent.com/103065341/202321632-b0769adc-5329-4388-b749-c8964d1bed04.png)

Ahora bien, debemos agregar la librería correspondiente para la placa; para ello debemos ir a la pestaña de "Herramientas", en donde enseguida veremos la opción de "Placa", nos colocamos sobre la opción "Gestor de tarjetas".

![Captura de pantalla (4246)](https://user-images.githubusercontent.com/103065341/202324873-23f83826-8132-4d99-98cc-d6f27f35fb02.png)

En dicha opción buscaremos e instalaremos la biblioteca correspondiente a nuestra placa (esp32). 

![Captura de pantalla (4248)](https://user-images.githubusercontent.com/103065341/202325218-02009a8d-d958-481d-bd30-9118202ef2f4.png)

Una vez instalada la biblioteca en nuestro IDE; regresaremos a la pestaña de "Herramientas", en donde iremos de nuevo a la opción de "Placa", una vez ahí denotaremos la biblioteca ya instalada como opción "ESP32 Arduino", y ahí buscaremos la opción "FireBeetle-ESP32" y la seleccionaremos.

![Captura de pantalla (4250)](https://user-images.githubusercontent.com/103065341/202326290-f8812258-62ca-43ee-b22e-c277f92a97c6.png)

Ya configurado todo lo anterior, estaremos listos para usar nuestra ESP32 con Arduino y nuestra computadora

# Bibliotecas generales a instalar 
Cabe destacar que para el correcto funcionamiento del código en Arduino, fue necesario instalar las siguientes bibliotecas relacionadas al uso de la placa y lograr conectarla mediante red a la base de datos en firebase.

![image](https://user-images.githubusercontent.com/103065341/204116075-c05c1e26-6713-4da7-9033-8b0f61e5d8a5.png)


![image](https://user-images.githubusercontent.com/103065341/204116081-7d3b5b11-42db-48b7-823e-aed14d6bdf32.png)

