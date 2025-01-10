# Gscheidunio

## Stückliste

| Anzahl | Bezeichnung  | Wert                                 |
|--------|--------------|--------------------------------------|
| 1      | Platine      | alle SMD-Bauteile bereits vorbestückt |
| 1      | IC-Sockel    | 8-pin                                |
| 1      | IC-Sockel    | 20-pin                               |
| 1      | IC-Sockel    | 28-pin                               |
| 1      | Quarzsockel  | 3-Pin                                |
| 1      | Quarz, 16MHz | bedrahtet                            |
| 1      | Buchsenleiste| 6-pin                                |
| 2      | Buchsenleiste| 8-pin                                |
| 1      | Buchsenleiste| 10-pin                               |
| 1      | Stiftleiste  | 2x3 pin                              |
| 1      | Stiftleiste  | 1x2 pin                              |
| 1      | Power-Jack   | PinØ 2.05mm                          |
| 1      | Steckjumper  | wenn gesteckt: Programmer-Mode      |

## Schaltplan

[Schaltplan als PDF](https://github.com/ehajo/Dokuwiki/blob/20566b93c3441690edacbb4868e4044a38d781a4/gscheiduino/gscheiduino-002_pdf_kunde_.pdf)

## Bestückplan

[Bestückplan als PDF](https://github.com/ehajo/Dokuwiki/blob/20566b93c3441690edacbb4868e4044a38d781a4/gscheiduino/gscheiduino-002.pdf)

## Abmessungen

Der Gscheiduino hat die selben Maße wie der originale Arduino™, lediglich der nutzlose "Ohrwaschl" wurde weggelassen. Hier findet ihr die Maße der Platine, einmal als PDF und einmal als 3D-Step-Datei:

[Maßzeichnung Gscheiduino V1.1](https://github.com/ehajo/Dokuwiki/blob/20566b93c3441690edacbb4868e4044a38d781a4/gscheiduino/gscheiduino-abmessungen-v11.pdf)

[3D-Stepdaten Gscheiduino V1.1](https://github.com/ehajo/Dokuwiki/blob/20566b93c3441690edacbb4868e4044a38d781a4/gscheiduino/gscheiduino-003.zip)

## Firmware für den Atmega32u2

Die aktuelle Firmware für den Gscheiduino ist 1.03 und kann hier heruntergeladen werden:
* [Firmware 1.03 Gscheiduino](https://github.com/ehajo/Dokuwiki/blob/20566b93c3441690edacbb4868e4044a38d781a4/gscheiduino/gscheiduino_v1-03.hex)

## Treiber

Um den Gscheiduino auf einem Windows-PC verwenden zu können, benötigt er folgende Treiber:

* [Treiber mkII](https://github.com/ehajo/Dokuwiki/blob/20566b93c3441690edacbb4868e4044a38d781a4/gscheiduino/ehajo_gscheiduino.zip)
* [Treiber USB2Serial](https://github.com/ehajo/Dokuwiki/blob/20566b93c3441690edacbb4868e4044a38d781a4/gscheiduino/ehajo_usb2serial.zip)

Will man den Gscheiduino und der Arduino-Oberfläche verwenden, kann man diesen einfach per Boardmanager hinzufügen!

## Pinout

> Es darf nur ein Mikrocontroller im Sockel sein

### Atmega328P-PU

Dieses Pinout gilt für Atmega328P-PU (Arduino-Standardcontroller) und Controller, mit gleichem Pinout (zB Atmega8)

![Pinout Gscheiduino mit M328P-PU](https://github.com/ehajo/Dokuwiki/blob/20566b93c3441690edacbb4868e4044a38d781a4/gscheiduino/gscheiduino-m328.png)

### Attiny2313A

Dieses Pinout gilt für AVR-Controller des Typs Attiny2313 und pinkompatible (zB Attiny4313)

![Pinout Gscheiduino mit T2313A](https://github.com/ehajo/Dokuwiki/blob/20566b93c3441690edacbb4868e4044a38d781a4/gscheiduino/gscheiduino-t2313.png)

### Attiny13A

Dieses Pinout gilt für AVR-Controller des Typs Attiny13 und pinkompatible (zB Attiny45)

![Pinout Gscheiduino mit T13](https://github.com/ehajo/Dokuwiki/blob/20566b93c3441690edacbb4868e4044a38d781a4/gscheiduino/gscheiduino-t13.png)

## Peripherie

Der Gscheiduino hat im Vergleich zum Original ein paar zusätzliche Features:

![Gscheiduino Peripherie](https://github.com/ehajo/Dokuwiki/blob/20566b93c3441690edacbb4868e4044a38d781a4/gscheiduino/gscheiduino-peripherie.jpg)

### TRST

TRST ist der Reset-Taster wie bei der original Arduino™/Genuino™ Platine. Dieser ist mit dem Reset-Pin des Zielprozessors verbunden und löst einen Reset aus, wenn der Taster gedrückt wird.

### IRST

IRST ist mit dem Reset-Pin des Atmega32u2 verbunden. Wenn diese Taste gedrückt wird, wird beim 32U2 ein Reset ausgelöst. Da PD7 mit R15 fix gegen GND verbunden ist, startet der 32U2 danach im Bootloader-Modus. Dadurch kann ein Firmware-Update des Chips durchgeführt werden ([hier beschrieben]( artikel:atmega_u-howto:flashen_flip )).

### 32U2-Switch

Mit Hilfe des 32U2-Switches kann der Modus des 32U2 ausgewählt werden. Ist die Verbindung geöffnet, startet der Chip wie ein original Arduino™/Genuino™ als USB-nach-Seriell-Wandler.

Bei geschlossenem Jumper startet der Chip als Programmiergerät, und zwar als Klon des AVR ISP mkII von Atmel. In diesem Modus hat man einen vollwertigen Programmer zur Hand, mit dem zum Beispiel folgendes möglich ist:

* Programmieren des Bootloaders in einen frischen Atmega328P
* Programmieren einer externen, eigenen Platine mittels 6-poligen ISP-Kabels
* Aufspielen von Software auf die gesteckten Mikrocontroller ohne Bootloader

Der Programmer ist 100% kompatibel zu Arduino™/Genuino™ (avrdude) und Atmel Studio.

### Power Switch

Der kleine unscheinbare Schalter zwischen Hohlstecker und USB-Buchse dient zur Auswahl der Betriebsspannung.

Standardmäßig laufen alle Arduino™/Genuino™ mit 5V. Hier kann die gesamte Platine auf 3,3V umgestellt werden und so externe Hardware verwendet werden, die nur 3,3V unterstützt (zB GPS-Module, SD-Karten, ...). Dies ermöglicht ein sehr effizientes und schnelles Prototyping.

### SJ1

Bei den Original Arduino™/Genuino™ Boards ist AREF nur mit dem externen Pin verbunden. Der Gscheiduino bietet mit dem Lötjumper die Möglichkeit, AREF mit VCC zu verbinden. Zusätzlich ist der Pin noch mit 100nF und einem Ferritbead gefiltert.

### SJ2

Auf der Unterseite befindet sich SJ2. Dieser verbindet Target-Reset mit dem Reset des Atmega32U2. Dies ermöglicht, dass der Atmega32U2 über den ISP-Stecker der Platine programmiert werden kann.

### Lötjumper 1

Lötjumper 1 auf der Unterseite der Platine ist derzeit ohne Funktion.
