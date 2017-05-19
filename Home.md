Bicicletero_RFID

SISTEMA DE ALARMA PARA BICICLETAS

PROBLEMA: El problema que se busca mitigar con el desarrollo de este proyecto, es el robo de bicicletas en un entorno como el de la Universidad Nacional sede Bogotá, la idea es brindar un sistema que permita dar una alarma rápida cuando se intente retirar del sitio de parqueo las bicicletas. Para ello se usará un tag RFID adherido a la bicicleta que será censado por un lector RFID ubicado en el sitio de parqueo de la bicicleta. Para retirar la bicicleta, será necesario que el usuario, pase por un panel (otro lector RFID) otro tag que estará vinvulado con el que está adherido a su bicicleta.

Requerimientos del proyecto, el sistema contará con los siguientes elementos

1- Censado de la bicicleta (Lector RFID)

2- Alarma sonora o visual.

3- Sistema de visualización parqueadero ocupado o no.

4- Teclado de para el ingreso de una TAG.

Cuando un usuario estacione la bicicleta, se activará de manera automática el sistema de censado que estará asegurando esta, eso mediante el reconocimiento de una etiqueta RFID que tendrá dicha bicicleta, además se encenderá un led rojo indicando que se empezó a censar. Así, si la bicicleta se intenta retirar del lugar donde fue estacionada, el lector RFID (que estará leyendo la etiqueta mencionada anteriormente) dejará de percibirla, por lo cual se dará una alerta, es decir,  si la bicicleta intenta retirarse sin antes desactivar el sistema de censado, se generará una alarma. Para desactivar el sistema de alarma y así poder retirar la bicicleta, se deberá presentar un carnet o tarjeta de identificación en el tablero de mando del bicicletero y como la tarjeta de identificación está relacionada con la etiqueta que porta la bicicleta, se desactivará el estacionamiento, encendiéndose un led verde que  indica que se puede retirar la bicicleta sin que se genere la alarma.

El tablero de mando está pensado para dos propósitos, uno el desactivar el censado y así poder retirar la bicicleta sin generar una alarma, dos ingresar una nueva tarjeta  de identificación.

### Propuestas de dispositivos iniciales:
KIT DE LLAVERO RFID
![](https://www.dropbox.com/home/digital%202?preview=RFID.jpg)



Este kit incluye todo lo necesario para hacer uso de la tecnología RFID con la cual podrás controlar dispositivos usando tarjetas de proximidad usando la interfaz SPI a 3.3V.
Especificaciones técnicas

Referencia chip: MFRC522 Soporta tarjetas tipo: mifare1 S50, mifare1 S70, Mifare UltraLight, Mifare Pro, Mifare DESFire Corriente de operación 13-26mA / DC 3.3V Corriente máxima: <30mA Protocolo RF: ISO14443A Dimensiones: 6 x 4 x 1 cm Color: Azul Peso: 350 g
Características tarjeta

Frecuencia de operación: 13.56MHz Velocidad de comunicación: 106KBPS Temperatura de operación: -20 ~ 50 ¿ Distancia de lectura/escritura : ≤ 10 cm Capacidad de sobreescritura: > 100.000 veces Capacidad de lectura: ilimitada
Características llavero

Frecuencia de operación: 13.56MHz Velocidad de comunicación: 106KBPS Capacidad: 8KB EEPROM Chip: Philips Mifare 1 S50 Distancia de lectura/escritura : 2.5 ~ 10 cm Tiempo de lectura/escritura : 1 ~ 2 ms Temperatura de operación: -20 ~ 85 ¿ Capacidad de sobreescritura: > 100.000 veces

http://articulo.mercadolibre.com.co/MCO-434449516-kit-rfid-rc522-con-lector-llavero-y-tarjeta-para-arduino-_JM





![diagrama de bloques general](https://cloud.githubusercontent.com/assets/25775237/26181044/8bcd164e-3b32-11e7-90b0-4669b16d351d.png)




Flujo
![](https://fb-s-b-a.akamaihd.net/h-ak-xfp1/v/t34.0-12/17410258_1137274433048124_2135659568_n.png?oh=0058e6c636e6eccb34290e4568086fd7&oe=58D3847B&__gda__=1490184483_9d7e340d2fd52b1b1656690df1e12d02)

![](https://fb-s-d-a.akamaihd.net/h-ak-xpl1/v/t34.0-12/17440081_1137274429714791_103294195_n.png?oh=deb76abe5177cee886c5daab69b17d69&oe=58D3A926&__gda__=1490267849_11b03b913243695692bf9ae88456bda1)