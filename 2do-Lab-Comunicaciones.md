# 2do Laboratorio Comunicaciones
***
Autores: Santiago Castañeda, Jonathan Briceño, Samuel Galvis, Fabian Vergara

_Universidad Militar Nueva Granada_
_2022_
***
## Descripción
Para esta practica se usaron varios componentes con la finalidad de entender y expandir muchos otros protocolos de comunicación, tales como el protocolo RS-485, bluetooth e I2C. Con cada uno vamos a realizar procedimientos diferentes dentro de un sistema en conjunto, con 2 microcontroladores vamos a hacer que se comuniquen entre si y a la vez envíen información de diferentes circuitos y otras aplicaciones que estén ejecutando de manera simultanea.
## Esquema
![Bus de Campo](https://user-images.githubusercontent.com/111394091/187822273-3d21868b-3c81-4f4e-b0ef-87906d3b8030.png)

## Materiales
1. 2 Microcontroladores (STM 32f76 o Arduino UNO)
2. Resistencia/Tiza
3. Jumpers/Conexiones
4. Protoboard
5. Motorreductor TT en L 170RPM 0.5Kg.cm 
6. Módulo Conversor TTL A RS-485 Max 485
7. MÓDULO BLUETOOTH MAESTRO/ESCLAVO HC-06
8. LCD 20X4 BACKLIGHT AZÚL
9. PLACA I2C ADAPTADORA LCD1602

## Conceptos Teóricos

Para nuestro marco teórico vamos a presentar y explicar los elementos mas importantes para este laboratorio, esos componentes y protocolos que nombramos previamente en la descripción. Los que permiten la comunicación serial en este caso. 

**- RS485**
Estándar de comunicación muy utilizado en aplicaciones de adquisición y control de datos. Permite incluir varios dispositivos RS485 en el mismo bus , conectado varios nodos entre sí 
![image](https://user-images.githubusercontent.com/111394091/187828889-e5ebf970-5277-4e62-840f-56c0ced8e716.png)

* Utiliza un cable de dos o tres hilos: Un hilo de datos. un hilo de datos invertidos y un hilo 0 
 *Puede alcanzar 100kbits/s a 1200m

**-I2C**
Es un puerto y protocolo de comunicación serial, define la trama de datos y las conexiones físicas para transferir bits entre 2 dispositivos digitales.
Los modos de comunicación en I2C se refieren a las distintas tramas que pueden formarse en el bus.
Existen principalmente dos modos de comunicación:
* Maestro-Transmisor y Esclavo-Receptor. Este modo se usa cuando se desea configurar un registro del esclavo I2C.
* Maestro-Receptor Y Esclavo-Transmisor. Se usa cuando queremos leer información del sensor I2C.
![image](https://user-images.githubusercontent.com/111394091/187829199-be13996f-b791-4e4c-8558-59756f5c9ec9.png)

Comunicación I2C Arduino

**-Bluetooth**
El Módulo Bluetooth HC-06 es un dispositivo que soporta conexiones inalámbricas a través del protocolo “Bluetooth”. Sirve para escuchar peticiones de conexión y para generar peticiones de conexión. Si algún dispositivo se conecta, el modulo transmite a este todos los datos que recibe desde un microcontrolador y viceversa. El módulo Bluetooth HC-06 dispone de 4 pines, solo puede actuar como esclavo, dispone de un juego reducido de instrucciones a las que atiende, permite:
* Una conexión sencilla y sin problemas mediante comandos AT a través de una puerta serie.
* La comunicación de voz y datos a través de una red inalámbrica llamada WPAN.


![image](https://user-images.githubusercontent.com/111394091/187830192-a32da971-fb0c-4a3a-992f-c7882bf6700a.png)


**-Resistencia shunt**
Es una resistencia de bajo valor óhmico; la cual se conecta en serie con la carga ( en este caso se conectará en serie con el motor, esto con el fin de medir un voltaje en función de la corriente, vale la pena recalcar que esta resistencia en baja para que el consumo de la resistencia shunt sea bajo estas también se usan como un elemento para la protección del circuito para limitar la corriente de la fuente.

![image](https://user-images.githubusercontent.com/111394091/187829354-7f0c840d-bdeb-40bf-b5f1-724ce8c14551.png)

## Resultados

El código de ambos arduinos se encuentra en la imagen a continuación:

![image](https://user-images.githubusercontent.com/111394091/191174944-c80a45eb-dbdf-4646-baef-f95c67dd28e8.png)

Teniendo los códigos respectivos para cada arduino, procedemos a realizar el montaje con los elementos ya mencionados en la sección de materiales, los cuales vamos a presentar en las siguientes imágenes, que aparte del montaje, tendrán la comprobación de la buena comunicación I2C para a LCD y la aplicación en el celular por medio de bluetooth:

![image](https://user-images.githubusercontent.com/111394091/191177756-f12893ff-fac6-4bbc-95f1-57b36fd459f8.png)
![image](https://user-images.githubusercontent.com/111394091/191177810-c5150343-12f0-4eeb-ae03-88c4be8a1ff0.png)
![image](https://user-images.githubusercontent.com/111394091/191177849-3a32b558-1eb3-455a-9250-68d5d11649a0.png)

## Conclusiones

-El modulo rs-485 para esta practica permitió la comunicación tanto para un arduino maestro a uno esclavo, donde no necesariamente se debe hacer una comunicación simplex habilitando en alto o bajo el modulo que le corresponde a cada Arduino para definir el receptor y el emisor. También se puede generar la comunicación dúplex  donde se correspondería a conectar los pines DI,DE,RE y R0, a un puerto del sistema embebido y configurarlo directamente por programación y no necesariamente manualmente de forma física.

-Se alcanzaron los conocimientos esperados en cuanto la configuración, programación e implementación del modulo Bluetooth HC-06 con arduino, junto con el desarrollo de la interfaz grafica para el celular diseñada con la herramienta app inventor.

-El protocolo RS485 opera en un sistema de voltaje diferencial; lo que permite ser más inmune al ruido. El sistema de voltaje diferencial también permite que el RS485 proporcione una distancia de transferencia de datos más larga y un uso de voltaje más bajo, lo que ayuda a aumentar la velocidad de los datos. En comparación vemos que el protocolo RS232 tiene como longitud máxima recomendada de 15 metros mientras que los cables de RS485 permiten longitudes de hasta 1.200 metros. Una resistencia tipo shunt en un circuito resulta muy conveniente al momento de querer realizar un monitoreo de la corriente, ya que esta nos da un voltaje en relación con el la corriente que circula por el sistema. Voltaje el cual es el empleado por en las entradas de un microcontrolador para la lectura de las señales.

