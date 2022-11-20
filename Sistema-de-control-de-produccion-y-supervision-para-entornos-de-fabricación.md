# Sistema de control de producción y supervisión para entornos de fabricación
***
Autores: Santiago Castañeda, Jonathan Briceño, Samuel Galvis, Fabian Vergara

_Universidad Militar Nueva Granada_
_2022_
***

# Descripción y planteamiento del problema

En las cadenas de producción como fábricas y almacenes, la supervisión es vital, tanto para que el proceso de producción no falle, así como para que el entorno laboral sea óptimo. Que los altos cargos puedan acceder a este tipo de información de manera fácil, rápida y sencilla puede mejorar en gran medida los aspectos mencionados anteriormente.

# Materiales

1.ESP32

2.SERVOMOTOR

3.RFID rc522

4.LCD

5.ARDUINO NANO

6.SENSOR DHT

7.POTENCIÓMETRO (Motor Banda Trans)

8.PROTO BOARD

9.SENSOR CNY

10.SENSOR DE FLEXIÓN (Galga)


# Conceptos Teóricos

En primera instancia,  debido a que este proyecto se puede emplear en cualquier fábrica, se hará uso del programa Solid Works para simular una fábrica y aportar más contexto en el proyecto. De forma física se utilizarán varios módulos que explicaremos a continuación junto con un controlador ARDUINO nano para varios de los sensores.
Dentro de los protocolos  a usar en este proyecto tenemos los siguientes:

**-MQTT**

El protocolo MQTT se ha convertido en uno de los principales pilares del IoT por su sencillez y 

ligereza. El funcionamiento del MQTT es un 

servicio de mensajería push con patrón publicador/suscriptor (pub-sub). Como vimos en la entrada anterior, en este tipo de infraestructuras los clientes se conectan con un servidor central denominado broker. Para filtrar los mensajes que son enviados a cada cliente los mensajes se disponen en topics organizados jerárquicamente. Un cliente puede publicar un mensaje en un determinado topic. Otros clientes pueden suscribirse a este topic, y el broker le hará llegar los mensajes suscritos. Por medio del módulo esp32 y este protocolo de comunicación IoT queremos comunicar nuestros sensores y demás módulos a un servidor en la plataforma de UBIDOTS 

**-UBIDOTS**

Ubidots es una plataforma de Internet de las cosas (IoT) que permite a las empresas crear aplicaciones IoT que convierten los datos de los sensores en conocimiento práctico y aplicable.

**-Comunicación Serial**

En telecomunicaciones y transmisión de datos, la comunicación serial es el proceso de enviar datos un bit a la vez, secuencialmente, a través de un canal de comunicación o bus de computadora. En este proyecto la comunicación serial la usaremos entre la esp32 y el arduino nano y de esta manera enviar la información de varios sensores a la esp32.

**-I2C**

I2C es un puerto y protocolo de comunicación serial, define la trama de datos y las conexiones físicas para transferir bits entre 2 dispositivos digitales. El puerto incluye dos cables de comunicación, SDA y SCL. Además el protocolo permite conectar hasta 127 dispositivos esclavos con esas dos líneas, con hasta velocidades de 100, 400 y 1000 kbits/s. También es conocido como IIC ó TWI – Two Wire Interface.
El I2C se utilizara para la LCD que mostrará la velocidad a la que gira el motor de una banda transportadora.
Cada uno de estos protocolos explicados anteriormente se usarán con un único propósito, brindar la información suficiente del entorno de producción a las personas y áreas correspondientes. Todo esto usando IoT con la plataforma UBIDOTS para circular esta información en tiempo real.

# Resultados

Para contextualizar presentamos el modelo en SolidWorks de lo que puede ser un ejemplo de una fábrica con esta tecnología:

![Captura de pantalla (426)](https://user-images.githubusercontent.com/111394091/202876332-523c4b21-971f-4c7c-b9e5-7cad921701f9.png)

![Captura de pantalla (427)](https://user-images.githubusercontent.com/111394091/202876382-4a14949c-1561-4a42-b807-06c707955963.png)

![Captura de pantalla (428)](https://user-images.githubusercontent.com/111394091/202877410-b3668890-955e-4c98-8e5e-9afba3ed7350.png)

En la Figura 1 se observa en perspectiva un ejemplo de una fábrica a la que se puede aplicar nuestro proyecto, en la parte exterior tenemos la entrada de personal, a cada individuo perteneciente a la fábrica se le asignará una tarjeta que lo identificara y le permitirá el ingreso y la salida, teniendo así un registro y un mayor control con el cumplimiento de su horario laboral. El dispositivo seguido a la puerta de entrada es donde se encuentra el RFID rc522 y desde aquí ocurrirá la comunicación con el servomotor y el envío de registro a ubidots.

Por último en la figura 3 se observa el area de logistica para el transporte de mercancía, de una banda transportadora al interior de la fábrica, se usara el sensor CNY para el conteo de material producido y aparte tenemos una segunda verificación con una báscula que por medio de un sensor de flexión pesara la mercancía que sale de la fábrica para su respectiva entrega.



El montaje no resultó para nada extenso, son varios sensores y componentes sin embargo para su practicidad se pueden ubicar en el sitio de interés de la fábrica. El montaje se observa en la Figura 4.

![image](https://user-images.githubusercontent.com/111394091/202877543-bb6489f3-b064-4f18-a94f-672e0ef638b1.png)


Para Ubidots el resultado fue el siguiente:

![image](https://user-images.githubusercontent.com/111394091/202877553-dd345a9f-0df8-4bdd-bd5c-cc1afee2c99b.png)

En ubidots se realizó la interfaz de una manera fácil y sencilla, permitiendo así que nos mostrara cada uno de nuestras variables de interés en tiempo real y de una forma clara. Como se observa en la figura 5, tenemos la notificación de alarma, seguido de ella la posición del servomotor de la puerta de entrada, tenemos la velocidad del motor de la banda transportadora. En la segunda fila nos encontramos con la humedad y la temperatura a la que se encuentra nuestro entorno de trabajo, y por último, el conteo de producto que sale por la banda transportadora.

Para la ESP32, entre su código más importante tenemos el detector junto a la puerta que permitirá o denegará el acceso a la fábrica.

![image](https://user-images.githubusercontent.com/111394091/202877569-c59985d2-600b-4691-ac56-eb74f9370dbe.png)

![image](https://user-images.githubusercontent.com/111394091/202877587-6af5d9c6-21ac-4bcb-8ede-282d8d32d7be.png)

El código usado para este apartado lo enseñamos en las próximas figuras:

![image](https://user-images.githubusercontent.com/111394091/202877604-9dfa16f7-3cdd-4a21-98d2-a7f50efe5eae.png)

![image](https://user-images.githubusercontent.com/111394091/202877656-cbf11246-87aa-41f8-9fb1-2af5f4a7ecc3.png)

Para el código usado en arduino nano, aparte del código de cada sensor como el sensor CNY o el potenciómetro, que son códigos ya conocidos y bastante sencillos tenemos lo siguiente:

![image](https://user-images.githubusercontent.com/111394091/202878715-042d44b8-d1d8-4c32-a49d-cde5a9e05012.png)

En la figura 10 se observa parte del código usado con el arduino NANO, con la función Serial.Write() enviamos el dato del tx del nano al rx de la esp32

![image](https://user-images.githubusercontent.com/111394091/202878782-23ca6488-a189-44fc-a026-6e3bca430f9a.png)

El código de la LCD con la información que va a proyectar y esto se muestra en la Figura 11, para el montaje se puede ver la LCD en la figura 12.

![image](https://user-images.githubusercontent.com/111394091/202878884-c5151b4b-77f9-4c06-b4d6-2575e0635a33.png)

Y por último nos queda ver las alertas que envía la plataforma de ubidots a los contactos y vías suministradas por el programador. En este caso el método de alerta es por medio de correo electrónico, la información llegará de la siguiente manera:

![image](https://user-images.githubusercontent.com/111394091/202878909-eff60b5b-c227-4efa-8b21-40efdadad610.png)

**ENLACES DEL PROYECTO EN FUNCIONAMIENTO:**

https://www.tiktok.com/@mechanics_and_actuators/video/7167866020630138117?is_copy_url=1&is_from_webapp=v1&lang=es

https://www.tiktok.com/@mechanics_and_actuators/video/7167866767996472581?is_copy_url=1&is_from_webapp=v1&lang=es

# Conclusiones

-El IoT (Internet de las cosas) es una tecnología que resulta muy importante para las aplicaciones de hoy en día, ya que permite el manejo o control de variables ya sean físicas o no de una manera remota; lo que reduce las operaciones in situ y permite una mayor independencia del proceso; además esta tecnología permite configurar alarmas o recordatorios que mantienen a la persona encargada al tanto del proceso.

-Durante la práctica de este laboratorio se logró conocer herramientas útiles e intuitivas en el ámbito de las comunicaciones por medio de internet así como lo es ubidots, plataforma que hace posible el IoT.

-Se verificó el funcionamiento de cada una de las partes del proyecto, Un proyecto que con los conocimientos necesarios y con ayudas propinadas por la plataforma de UBIDOTS, puede ser de gran utilidad como para este caso, un proceso industrial que requiera el monitoreo de las variables más relevantes dentro del lugar de producción.

# Referencias

[1]https://www.luisllamas.es/que-es-mqtt-su-importancia-como-protocolo-iot/ 

[2]https://ubidots.com/blog/ubidots-y-nxtiot-se-asocian-para-darle-vida-a-los-objetos/ https://openwebinars.net/blog/iot-que-es-para-que-sirve-y-como-funciona/












