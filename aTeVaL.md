# 200.018 aTeVaL-Board

## Schaltplan

Schaltplan zu Version 2.0: [Schaltplan v2.0](https://github.com/ehajo/Dokuwiki/blob/3b9628bf694d6f6ce74696a431e5241f694e0d8a/aTeVaL/ateval-2_00-schaltplan.pdf)

~~[Schaltplan-005](https://github.com/ehajo/Dokuwiki/blob/3b9628bf694d6f6ce74696a431e5241f694e0d8a/aTeVaL/evalboard-005.pdf)~~

~~[Schaltplan-004](https://github.com/ehajo/Dokuwiki/blob/3b9628bf694d6f6ce74696a431e5241f694e0d8a/aTeVaL/evalboard-004.pdf)~~

## Bestückplan

Der Bestückplan zu Version 2.0:  [Bestückplan als PDF](https://github.com/ehajo/Dokuwiki/blob/3b9628bf694d6f6ce74696a431e5241f694e0d8a/aTeVaL/ateval-2_00-best.pdf)

## Integrierte Testhardware

Das aTeVaL-Board besitzt bereits einige zusätzliche Hardware, um die ersten Tests zu verwirklichen. Die Hardware ist an folgende Pins angeschlossen:

| Bezeichnung | Attiny13 | Attiny2313 | Atmega8 | Atmega16 |
|-------------|----------|------------|---------|----------|
| LED 1 rot   | X        | PD6        | PD6     | PD6      |
| LED 2 gelb  | X        | PD5        | PD5     | PD5      |
| LED 3 grün  | X        | PB2        | PB0     | PB2      |
| Taster 1    | X        | PD2        | PD2     | PD2      |
| Taster 2    | X        | PD3        | PD3     | PD3      |
| Taster 3    | X        | PD4        | PD4     | PD4      |
| Poti 1      | X        | X          | PC1 (ADC1) | PA1 (ADC1) |
| Poti 2      | X        | X          | PC0 (ADC0) | PA0 (ADC0) |
| Summer      | X        | X          | PD7     | PD7      |

## Treiberinstallation

eHaJo bietet signierte Treiber für Windows an. Das Board ist also mit allen modernen Windows-Versionen kompatibel.

Die Treiber können hier heruntergeladen werden: 
* [Signierter Treiber mkII](https://github.com/ehajo/Dokuwiki/blob/062531365343ebd0432d552b877b04a877f9cb80/aTeVaL/ehajo_avrisp_mkii.zip) 
* [Signierter Treiber USB2Seriell](https://github.com/ehajo/Dokuwiki/blob/548559da50fb35324d53b3075ac6d0cd1c3ef763/aTeVaL/ehajo_usb2serial.zip)

Der Treiber basiert auf dem libUSB-Projekt, alle Infos dazu findest du hier: [Link zum libusb-win32 Projekt](http://sourceforge.net/p/libusb-win32/wiki/Home/)

## Pinout

Die Pinouts des 40-poligen Wannensteckers passend zu den Sockeln findest du hier:

![Pinout Attiny13](https://github.com/ehajo/Dokuwiki/blob/300b4761eaf12767df95ebbabb246aa9ba141488/aTeVaL/attiny13_40pinout.png)
![Pinout Attiny2313](https://github.com/ehajo/Dokuwiki/blob/300b4761eaf12767df95ebbabb246aa9ba141488/aTeVaL/attiny2313_40pinout.png)
![Pinout Atmega8](https://github.com/ehajo/Dokuwiki/blob/300b4761eaf12767df95ebbabb246aa9ba141488/aTeVaL/atmega8_40pinout.png)
![Pinout Atmega16](https://github.com/ehajo/Dokuwiki/blob/300b4761eaf12767df95ebbabb246aa9ba141488/aTeVaL/atmega16_40pinout.png)

## Lötjumper

![Bild Lötjumper](https://github.com/ehajo/Dokuwiki/blob/0bfc0cc7bfa1fa35514e481b01900ba9b78dd05d/aTeVaL/ateval-2_0-solderjumper.jpg)

### LEDs
Mit diesen Lötjumpern können die Leuchtdioden LED1, LED2 und LED3 an die Mikrocontroller angeschlossen werden. Für die ersten Versuche ist es sehr empfehlenswert, diese Lötjumper zu verbinden, eine aufleuchtende LED als Debug-Ausgabe kann oft sehr hilfreich sein.

### Bootloader
Dieser Lötjumper verbindet CTS der seriellen Schnittstelle über einen Kondensator mit dem Reset der Ziel-Controller.

Dadurch kann zB Arduino vor dem Programmieren einen Reset auslösen und den Chip in den Bootloader schicken.

### SPKR
Mit diesem Lötjumper kann der Lautsprecher angeschlossen werden.

### I2C-Pullups
Mit diesem Lötjumper werden die zwei 10k Pullups der I²C-Leitungen (SDA, SCL) mit VCC verbunden.

## Firmware

Die aktuelle Firmware ist v1.07 und kann hier heruntergeladen werden: [Link zur Firmware 1.07](https://github.com/ehajo/Dokuwiki/blob/dcadcb9d2d92b2c76d431f6e24c0899f60ace76a/aTeVaL/avrisp-mkii_v1-07.hex)
