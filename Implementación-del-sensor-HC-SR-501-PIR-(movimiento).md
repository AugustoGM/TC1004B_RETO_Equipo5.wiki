Continuando con la implementación de otro sensor, seguimos ahora con el de movimiento el cual cuenta con 3 conexiones para los pines de la ESP32, que básicamente son el de tierra, el de voltaje y finalmente la conexión a un pin de salida el cual tiene como salida en este caso para el sensor de movimiento; una salida digital la cual se basa en detectar si o no se detecta un movimiento. Observando así el siguiente diagrama el cual nos dice como quedarían las conexiones entre el sensor y los pines de nuestra ESP32:

<img width="716" alt="Captura de Pantalla 2022-11-28 a la(s) 2 29 25" src="https://user-images.githubusercontent.com/118226099/204229891-4bafba3c-a10f-49d5-affb-31a78780a428.png">

<img width="977" alt="Captura de Pantalla 2022-11-28 a la(s) 3 50 33" src="https://user-images.githubusercontent.com/118226099/204247074-0df713a3-a786-438e-9d31-edafd97dae29.png">

<img width="930" alt="Captura de Pantalla 2022-11-28 a la(s) 3 50 48" src="https://user-images.githubusercontent.com/118226099/204247136-b54431ce-e93c-4e27-b693-95127b44ee0e.png">

Teniendo ahora como inicio un código base el cuál ocupamos de la siguiente liga:
y lo fuimos modificando a nuestra conveniencia para conectar correctamente todo y poder hacerlo funcionar de forma adecuada, por lo que a continuación primeramente observamos que vamos a declarar los int de la conexión digital del pin 15 de la ESP32, al igual que debemos inicializar con un estado recurrente del pin el cual principalmente estará en lOW como se puede observar en este apartado del código:

<img width="625" alt="Captura de Pantalla 2022-11-28 a la(s) 2 32 24" src="https://user-images.githubusercontent.com/118226099/204230481-b768a375-e2bc-4c10-86c3-fdfb668df630.png">

Continuando con la función de void loop la cual principalmente se ocupa un loop para que se puedan ir cambiando los valores recurrentes que los sensores van a ir tomando y se manden constantemente a la firebase. Entonces tendremos que primeramente se declara una variable llamada mov, después observamos que se guardará el estado previo del pin que será LOW y con digitalRead haremos que se lea el nuevo estado. Creando así un condicional if el cual tendrá como principal acción que si el estado previo del pin que es LOW cambia al pin que se estará leyendo como nuevo estado a HIGH que significa que se esta detectando algo, se dará un 1 al valor de detección y se imprimirá el mensaje de **"Motion detected"** y con el else pondremos ahora cuando no detecte movimiento que será cuando pase del estado previo que estará en HIGH porque se esta detectando movimiento a LOW que será cuando ya no se detecte movimiento entonces se dará un 0 al valor de mov de detección y se imprimirá el mensaje de **"Motion stopped"** que significa que ya no hay movimiento.

<img width="837" alt="Captura de Pantalla 2022-11-28 a la(s) 2 39 30" src="https://user-images.githubusercontent.com/118226099/204231843-0e02f4aa-bd99-4b85-bf73-6eb542fbd642.png">

Ahora podremos mandar lo que se estará detectando a la firebase, por lo que hacemos un ciclo el cual llame a la firebase y con un setInt vamos a poner el valor de mov que esta detectando el sensor anteriormente y también ponemos a donde se va a mandar este valor que será a "test" de la firebase y le ponemos el nombre de como queremos que se etiquete ese valor que en este caso será "movimiento" y con ello se mandará el estado recurrente de la detección de si hay movimiento o no con un 1 o un 0 dependiendo del caso.

<img width="520" alt="Captura de Pantalla 2022-11-28 a la(s) 2 43 45" src="https://user-images.githubusercontent.com/118226099/204232639-91f5bf04-9cac-497d-b073-8acadc6d8c27.png">

Finalmente podemos hacer una prueba con la app de MIT app inventor la cual como ya explicamos en el apartado de App Inventor se va a leer este valor de la firebase y se va a mostrar también en la app. Teniendo como un ejemplo la siguiente prueba en la cual observamos que se esta mandando un 1 debido a que se esta detectando el movimiento de mi mano por el sensor y también se muestra correctamente en la firebase.

<img width="613" alt="Captura de Pantalla 2022-11-28 a la(s) 3 51 34" src="https://user-images.githubusercontent.com/118226099/204247325-0a62d7bb-bbe2-407b-b621-4093a4ca6eb7.png">

<img width="309" alt="Captura de Pantalla 2022-11-28 a la(s) 2 45 34" src="https://user-images.githubusercontent.com/118226099/204232998-411f5fee-3146-4612-b091-b468ce2f54e3.png">

Al igual que se muestra correctamente en la  aplicación, debido a que se esta haciendo correctamente la lectura de la etiqueta **"movimiento"** de la firebase con el siguiente conjunto de bloques de app Inventor:

<img width="427" alt="Captura de Pantalla 2022-11-28 a la(s) 2 48 58" src="https://user-images.githubusercontent.com/118226099/204233757-29029126-7666-439a-b05b-e3b2fa476389.png">

<img width="335" alt="Captura de Pantalla 2022-11-28 a la(s) 2 46 10" src="https://user-images.githubusercontent.com/118226099/204233124-395dd58e-eb7c-4d29-93df-e2928ca0dc17.png">





