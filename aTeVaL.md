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

Der Treiber kann hier heruntergeladen werden: [Signierter Treiber mkII](https://github.com/ehajo/Dokuwiki/blob/062531365343ebd0432d552b877b04a877f9cb80/aTeVaL/ehajo_avrisp_mkii.zip)

Der Treiber basiert auf dem libUSB-Projekt, alle Infos dazu findest du hier: [Link zum libusb-win32 Projekt](http://sourceforge.net/p/libusb-win32/wiki/Home/)

## Pinout

Die Pinouts des 40-poligen Wannensteckers passend zu den Sockeln findest du hier:

![Pinout Attiny13](https://github.com/ehajo/Dokuwiki/blob/300b4761eaf12767df95ebbabb246aa9ba141488/aTeVaL/attiny13_40pinout.png)
![Pinout Attiny2313](https://github.com/ehajo/Dokuwiki/blob/300b4761eaf12767df95ebbabb246aa9ba141488/aTeVaL/attiny2313_40pinout.png)
![Pinout Atmega8](https://github.com/ehajo/Dokuwiki/blob/300b4761eaf12767df95ebbabb246aa9ba141488/aTeVaL/atmega8_40pinout.png)
![Pinout Atmega16](https://github.com/ehajo/Dokuwiki/blob/300b4761eaf12767df95ebbabb246aa9ba141488/aTeVaL/atmega16_40pinout.png)

