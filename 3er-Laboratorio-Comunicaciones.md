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


## Bibliografía

https://www.luisllamas.es/que-es-mqtt-su-importancia-como-protocolo-iot/
https://ubidots.com/blog/ubidots-y-nxtiot-se-asocian-para-darle-vida-a-los-objetos/
https://openwebinars.net/blog/iot-que-es-para-que-sirve-y-como-funciona/





