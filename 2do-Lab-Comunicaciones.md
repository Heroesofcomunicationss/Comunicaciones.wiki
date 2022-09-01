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
1. 2 Microcontroladores (STM 32f76 y Arduino UNO)
2. Resistencia/Tiza
3. Jumpers/Conexiones
4. Protoboard
5. Motorreductor TT en L 170RPM 0.5Kg.cm 
6. Módulo Conversor TTL A RS-485 Max 485
7. MÓDULO BLUETOOTH MAESTRO/ESCLAVO HC-05
8. LCD 20X4 BACKLIGHT AZÚL
9. PLACA I2C ADAPTADORA LCD1602

## Conceptos Teóricos

Para nuestro marco teórico vamos a presentar y explicar los elementos mas importantes para este laboratorio, esos componentes y protocolos que nombramos previamente en la descripción. Los que permiten la comunicación serial en este caso. 

**- RS485**
Estándar de comunicación muy utilizado en aplicaciones de adquisición y control de datos.Permite incluir varios dispositivos RS485 en el mismo bus , conectado varios nodos entre sí 


*Utiliza un cable de dos o tres hilos: Un hilo de datos. un hilo de datos invertidos y un hilo 0 
*Puede alcanzar 100kbits/s a 1200m
