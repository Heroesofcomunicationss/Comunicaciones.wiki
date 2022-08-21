# 1er Laboratorio Comunicaciones
***
Autores: Santiago Castañeda, Jonathan Briceño, Samuel Galvis, Fabian Vergara

_Universidad Militar Nueva Granada_
_2022_
***
## Descripción
En este laboratorio inspeccionaremos y utilizaremos la comunicación serial y el protocolo CP2102 para comunicar un sistema embebido(Arduino) con un computador, nuestro arduino tomara y digitalizara los valores de 3 sensores y los enviara de manera ordenada al computador, en este usaremos una interfaz grafica con 4 botones, estos nos permitirán poder visualizar y graficar los datos de los sensores a necesidad del proyecto y los objetivos planteados.

## Esquema
![Protocolo de Comunicacion](https://user-images.githubusercontent.com/111394091/185010349-7254e549-d9f9-4f36-bc18-327fec906e73.png)

## Materiales
1. Sensor Resistivo(Potenciómetro)
2. Sensor Óptico CNY70
3. Sensor de Temperatura LM30
4. Sistema Embebido (Arduino)
5. Computadora
6. Dispositivo CP2102
7. Programa Matlab

## Conceptos Teóricos
**_Comunicación serial_**
Es un protocolo de comunicación entre diferentes dispositivos, la mayoría de las computadoras hoy en día vienen con este tipo de comunicación a través de un puerto USB, módulos como el CP2102 conversores USB a serial TTL o también se puede encontrar algunas a través de un puerto RS-232.
Esta permite la transmisión-recepción bit a bit de un byte entero; vale la pena recalcar que este protocolo permite alcanzar mayores distancias (un cable de comunicación serial puede llegar a los 1200 metros); generalmente se emplea el formato ASCII para la transmisión de datos.
Las características más importantes de comunicación serial son: 

**Velocidad de transmisión (baud rate):** este número hace referencia a el número de bits por segundo al que se transmite la información; es decir 4800 baudios representan 4800 bits por segundo; comúnmente la velocidades más usadas son: 115200, 9600, 4800 y aunque se pueden tener velocidades más altas esto reduciría la distancia máxima posible entre dispositivos.

**Bits de datos:** con esto nos referimos a la cantidad de bits (palabra) en la transmisión; vale la pena recalcar que el tamaño del paquete no siempre es necesariamente 8 bits, ya que también se usan 5, 7 este número depende de del tipo de información que se transfiera.

_**Elementos usados:**_

**LM35:** es un sensor de temperatura que generalmente se conecta a una fuente de 5V y luego proporciona las lecturas directamente a la salida analógica en grados Celsius;  por cada grado centígrado medido, entregará en su salida un valor de voltaje de 10 mV.


**Potenciómetro:** Un potenciómetro es un elemento electrónico que permite tener una  resistencia variable entre cada extremo y una conexión a un control deslizante. Podemos mover el control deslizante para aumentar o disminuir la resistencia general. El propósito de este componente es permitirnos obtener un valor variable entre los extremos, que podemos controlar nosotros mismos.

**Sensor CNY70:** Es un sensor óptico infrarrojo, de un rango de corto alcance que se utiliza para detectar colores de objetos y superficies. Su uso más común es para construir pequeños robots seguidor de líneas. Contiene un emisor de radiación infrarroja (fotodiodo) y un receptor (fototransistor). El fotodiodo emite un haz de radiación infrarroja, el fototransistor recibe ese haz de luz cuando se refleja sobre alguna superficie u objeto.

**Sharp:** Un sensor SHARP es un sensor óptico capaz de medir la distancia entre él y un objeto, para esto el sensor con la ayuda de un emisor infrarrojo y un receptor miden la distancia usando triangulación.

**MÓDULO CP2102 CONVERSOR USB A SERIAL TTL**
![image](https://user-images.githubusercontent.com/111394091/185539458-ce5a90f5-d862-4e04-abb4-c5a4bfc14374.png)
Este módulo permite conectar tarjetas de desarrollo (para este caso arduino) con el puerto UART de la computadora para asi establecer un sistema de comunicacion 

**Especificaciones técnicas :**

Chip: CP2102
Especificación USB 2.0 de velocidad completa de 12 Mbps
Conector USB: USB tipo A
Voltaje de salida: 5V(max. 1A) y 3.3V(max. 10mA)
Pines salida (TTL): +3.3V, RST, TXD, RXD, GND y + 5V
Transceiver USB integrado, no requiere de resistencias externas
Cristal oscilador integrado
Regulador de voltaje de 3.3V interno
Buffer de recepción de 576 Bytes
Buffer de transmisión de 640 Bytes
Led de: POWER/TX/RX
Sistemas Operativos soportados: Windows 10, 8, Vista, 7, XP, 2000, 98SE y Linux 2.40(en adelante)
Temperatura de trabajo: -40° a 80°C
Dimensiones: 47*16*5 mm
Peso: 5 gramos




## Resultados

CODIGO EN ARDUINO:

![image](https://user-images.githubusercontent.com/111394091/185540918-680c461b-8406-4cf5-a979-24f9199f7279.png)

CODIGO DE LOS 3 SENSORES PARA LLA INTERFAZ DE MATLAB:

![image](https://user-images.githubusercontent.com/111394091/185541667-d3625652-741d-45d8-8c56-16b7fb2c93d1.png)

GRAFICAS EN TIEMPO REAL DE LOS DATOS DE LOS 3 SENSORES:

![image](https://user-images.githubusercontent.com/111394091/185541752-fa8dd98f-9d2a-42b9-add4-6299e2ff47b7.png)




## Conclusiones

- El protocolo RS232 posee un rango de salida de nivel alto para el driver de un rango entre 3 Voltios a 15 Voltios y para un nivel bajo de entre 3 a -15 Voltios, algo completamente diferente a la lógica TTL actual. Esto nos permite mayores distancias de cableado y comunicación, siendo estas hasta de 15 m.
- La comunicación RS232 es una de las mas versátiles, no solo por las distancias que puede manejar, por la gran resistencia al ruido sino también por su simplicidad, esto la hace compatible con muchos dispositivos y microcontroladores sencillos con velocidades de comunicación no muy exigentes.
- Como se evidencio en la sustentación, muchos de los sensores tienen variaciones significativas debido al ruido, factores como calidad etc. Es por esto que siempre es recomendable promediar los múltiples valores que envía el sensor para capturar y así filtrar la señal.

