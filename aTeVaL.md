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

Eine Anleitung zur Installation des Programmiergeräts gibt es hier: [Installation von libUSB für den mkII-Clone](artikel:libusb-mkiiclone)

## Weitere Informationen

Weitere nützliche Informationen und Democode findet man [hier im Artikel über das aTeVaL-Board](artikel:ateval).
