# 3er Laboratorio Comunicaciones
***
Autores: Santiago Castañeda, Jonathan Briceño, Samuel Galvis, Fabian Vergara

_Universidad Militar Nueva Granada_
_2022_
***
## Descripción
Para esta practica de laboratorio se quieren abarcar varios temas relacionados al famoso IoT, o como es conocido comúnmente, el internet de las cosas por el significado de sus siglas. En este caso se quiere implementar una solución por este medio a un problema en la agricultura basándonos en el protocolo MQTT (MQ Telemetry Transport). Por medio de sensores y otras herramientas se propone aumentar la información del entorno en un invernadero y así mismo utilizar la plataforma de servicios en la nube de IoT Ubidots tanto como Broker MQTT como para el procesamiento, almacenamiento, visualización de datos, posible envió de alertas etc.
## Esquema

![Alerta (1)](https://user-images.githubusercontent.com/111394091/195233435-3efc41f8-ac3f-4f09-aec9-6435212ee6f2.png)


## Materiales

Para esta practica implementaremos los siguientes componentes
1. Sensor CNY70.
2. Fotorresistencia.
3. Un DTH que medirá humedad y temperatura.
4. Una computadora con conexión a internet.


## Conceptos Teóricos

**-IOT**

En los últimos años el lector se habrá topado con conceptos como “Internet of Things”, “Internet de las Cosas” o con las siglas en inglés “IoT”. Su uso cada vez más extendido dentro y fuera de la red, tanto en medios especializados como generalistas, relacionándolo con sectores tan diferentes como el industrial, logístico, agrícola o salud, nos indica la importancia del IoT y su estrecha vinculación con la actual transformación de dichos sectores.
![image](https://user-images.githubusercontent.com/111394091/195209481-fad4f9cd-2551-4c15-b223-7aed8d2cd672.png)


El concepto de Internet de las Cosas presenta una gran variedad de definiciones, con ligeras diferencias entre ellas. En algunos casos, compañías como Cisco System van un paso más allá, viendo en el IoT la evolución natural a la que tiende internet. No obstante, todas esas definiciones tienen dos ingredientes como denominador común:
 
La conexión o el internet entre objetos o "cosas" por medio de diferentes protocolos de comunicación y las propias "cosas" que representan cualquier elemento físico que genere y sea capaz de intercambiar datos con un propósito. Ahora bien, como hacemos posible esto? Este proceso de comunicación, cada vez más complejo debido a la evolución del IoT, tiene dos ingredientes imprescindibles: La identificación y el protocolo.
Para que los dispositivos puedan comunicarse entre sí, es necesario que estos puedan identificarse entre sí como entidades únicas, por lo que existe diferentes identificadores o esquemas de identificación dentro del IoT. Los identificadores se pueden categorizar como: identificador de objeto, identificador de comunicación e identificador de aplicación. Y para los protocolos, hay varios y la comunicación puede ser muy variada, aunque la más extendida, y con diferencia, es la comunicación inalámbrica, siendo los protocolos basados en tecnologías inalámbricas los más usados. Atendiendo al alcance de la comunicación, debemos diferenciar entre corta, media y larga distancia.

Como ya se ha mencionado, la gran versatilidad de esta tecnología hace que pueda ser aplicada y desarrollada en ámbitos muy diferentes. Por otro lado, su cualidad de inteligencia hace que sea muy atractiva en sectores donde esta capacidad puede marcar la diferencia, siendo un elemento que decante la balanza a favor o en contra. Una amplia variedad de sectores está adoptando esta tecnología para simplificar, mejorar, automatizar, optimizar y/o controlar diferentes procesos.

**-MQTT**

El protocolo MQTT se ha convertido en uno de los principales pilares del IoT por su sencillez y ligereza. Ambos son condicionantes importantes dado que los dispositivos de IoT, a menudo, tienen limitaciones de potencia, consumo, y ancho de banda. MQTT son las siglas MQ Telemetry Transport, aunque en primer lugar fue conocido como Message Queing Telemetry Transport. Es un protocolo de comunicación M2M (machine-to-machine) de tipo message queue.
El funcionamiento del MQTT es un servicio de mensajería push con patrón publicador/suscriptor (pub-sub). Como vimos en la entrada anterior, en este tipo de infraestructuras los clientes se conectan con un servidor central denominado broker.
Para filtrar los mensajes que son enviados a cada cliente los mensajes se disponen en topics organizados jerárquicamente. Un cliente puede publicar un mensaje en un determinado topic. Otros clientes pueden suscribirse a este topic, y el broker le hará llegar los mensajes suscritos.
![image](https://user-images.githubusercontent.com/111394091/195216837-bf2dcae6-d0ee-4600-8666-07c5ec99f8d1.png)
Uno de los componentes más importantes del protocolo MQTT es la definición y tipología de los mensajes, ya que son una de las bases de la agilidad en la que radica su fortaleza. Cada mensaje consta de 3 partes:
![image](https://user-images.githubusercontent.com/111394091/195216916-18e1e1c2-de4c-4287-9cdf-98ceeb2daa71.png)


**-Ubidots**

Y por ultimo definiremos que es Ubidots, Ubidots es una plataforma de Internet de las cosas (IoT) que permite a las empresas crear aplicaciones IoT que convierten los datos de los sensores en conocimiento práctico y aplicable. Contratar a un equipo de ingeniería para desarrollar una aplicación IoT que funcione y se vea bien es costoso tanto en tiempo como en dinero, así que este es hecho para todos. Ubidots es un recurso eficiente y económico para integrar el poder de IoT en su negocio o proyecto de investigación.

## Resultados

Antes de hablar de los montajes finales, nuestra interfaz en ubidots y el código en arduino, no se nos puede olvidar implementar las debidas librerías para que trabajen con arduino.
La primera es la librería del sensor DHT11. 

![image](https://user-images.githubusercontent.com/111394091/197663033-c109bc73-d242-46dc-b649-9485d5f2812d.png)

Y la segunda librería es claramente la del integrado  ESP32. Para esto nos vamos a ubidots a descargar el archivo comprimido ZIP que después introduciremos en arduino. 

![image](https://user-images.githubusercontent.com/111394091/197663480-651f9b95-1142-44f6-8829-bb6fa66a6ec8.png)
 
Luego de haber implementado estas librerías ya procedimos a analizar nuestros códigos de arduino:

![image](https://user-images.githubusercontent.com/111394091/197664557-040645b7-cbd4-4e8a-a614-d3021c0f92ee.png)
![image](https://user-images.githubusercontent.com/111394091/197664985-ba48b6b0-d7a0-4aab-80f6-54ff2a939edd.png)

En la primera imagen, aunque se encuentra comentado, lo que haremos es incluir las librerías y posterior a eso definir cada uno de los pines de nuestro modulo ESP32, introduciremos todas las variables necesarias como el token que se nos será dado por la plataforma de UBIDOTS, el SSID y contraseña con la que se podrán conectar a nuestra tarjeta. Después definimos e incluimos las diferentes funciones que ya vienen con la librería para logar la conexión con la plataforma ubidots. Después de esto el código es bastante sencillo, únicamente logramos adquirir los datos por medio de un condicional, los asignamos a variables y los enviaos a ubidots por medio de las funciones antes mencionadas.

Luego de tener nuestro código listo en arduino, se procedió a configurar la plataforma ubidots y crear las diferentes variables correspondientes al invernadero que queríamos implementar. 

![image](https://user-images.githubusercontent.com/111394091/197687416-3ecc8ee5-1222-430e-90b7-bdbc6b1c38e3.png)

Eventualmente, aparte de poder configurar cada una de las variables que podíamos extraer de nuestro invernadero, en ubidots también podemos crear y personalizar eventos que enviaran alertas a donde queramos, esto lo pudimos realizar en la pestaña que esta seguida a la de configuración de variables( THEN actions), en esta pestaña se nos permite adjuntar correos electrónicos y personalizar el mensaje que queremos enviar, así como también por SMS.

![image](https://user-images.githubusercontent.com/111394091/197696387-88ef8f62-e903-4ee4-ba3c-7f69963a5b72.png)

Como ultima etapa configurable, podemos indicarle a ubidots los horarios y tiempos específicos en donde deseamos recibir estas alertas o simplemente información de nuestras variables.

![image](https://user-images.githubusercontent.com/111394091/197696608-bb2ddabe-6166-4884-91dc-c4056b315292.png)

Y es así como podemos comunicar nuestro invernadero con nuestro teléfono por medio de la plataforma, una vez terminamos toda esta etapa de configuración y preparación, únicamente queda observar los resultados... Por tanto obtuvimos una interfaz en ubidots bastante sencilla y con un diseño elegante y minimalista donde tenemos la información de cada uno de los sensores o variables:

![image](https://user-images.githubusercontent.com/111394091/197697186-f9e812b1-c7c2-4484-a3f9-29b3b88ff62a.png)

De la misma forma verificamos que ubidots retornara los datos de manera correcta a nuestro arduino:

![image](https://user-images.githubusercontent.com/111394091/197697577-884b0fde-3d06-4f86-8eee-1c36877ebc5e.png)

Y efectivamente llegaron a nuestro correo alertas de cada una de las variables, indicándonos el valor que tomaba la fotorresistencia y la hora del testeo:

![image](https://user-images.githubusercontent.com/111394091/197697905-63b2ab2d-0d26-4159-8f5e-2081e8e59676.png)

Por ultimo en la plataforma logramos la manera de graficar las variables en el tiempo y hacerlas accesibles al usuario con el fin de poder analizar (si se requiere) mas a detalle el entorno de nuestro invernadero y el funcionamiento de los sensores:

![image](https://user-images.githubusercontent.com/111394091/197698807-e1e8d10e-0b01-49fa-97b7-a551131bb0a0.png)
![image](https://user-images.githubusercontent.com/111394091/197698840-5f50edfa-bda7-438f-810f-ffdd88a6e55d.png)

Por último adjuntamos fotos del funcionamiento de la comunicación en el laboratorio por computador, celular y del montaje en cuestión:

![image](https://user-images.githubusercontent.com/111394091/197699111-f590cb40-8b3e-4fe2-92d5-2f6c61394df1.png)
![image](https://user-images.githubusercontent.com/111394091/197699124-4fcb0322-77ab-48b4-893b-25ca21112e6a.png)
![image](https://user-images.githubusercontent.com/111394091/197699153-ba5ad254-242e-4e8e-b9f6-bd94e25d5e27.png)

## Conclusiones

-El IoT (Internet de las cosas) es una tecnología que resulta muy importante para las aplicaciones de hoy en día, ya que permite el manejo o control de variables ya sean físicas o no de una manera remota; lo que reduce las operaciones in situ y permite una mayor independencia del proceso; además esta tecnología permite configurar alarmas o recordatorios que mantienen a la persona encargada al tanto del proceso.

-La comunicación mediante el protocolo MQTT y el software ubidots permitió una comunicación efectiva del sistema agrícola; en donde se generaban mensajes automáticamente al correo de una persona encargada cuando no se estaban cumpliendo las condiciones óptimas para el desarrollo de las plantas, lo cual es muy útil ya que la notificación se da solo en el momento necesario y se alerta a la persona encargada.

-Durante la practica de este laboratorio se logro conocer herramientas útiles e intuitivas en el ámbito de las comunicaciones por medio de internet así como lo es ubidots, plataforma que hace posible el IoT.











## Bibliografía

https://www.luisllamas.es/que-es-mqtt-su-importancia-como-protocolo-iot/
https://ubidots.com/blog/ubidots-y-nxtiot-se-asocian-para-darle-vida-a-los-objetos/
https://openwebinars.net/blog/iot-que-es-para-que-sirve-y-como-funciona/





