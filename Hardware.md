# Raspberry Pi (3B+ oder Zero W)
[Offizielle Dokumentation](https://www.raspberrypi.org/documentation/hardware/raspberrypi/README.md)

## GPIO
Der GPIO Header ist die Schnittstelle zu den Digitalen Ein- und Ausgängen.

Output: **3.3V @ 0.016A**

![Raspi Header](https://i.stack.imgur.com/QGVhr.png)

## Einspeisung
Input: **5V @ 2A**

Das Raspberry kann über 2 verschiedene Arten gespiesen werden:
* Micro-USB
* GPIO (ist nicht gegen Überspannung geschützt)

(Beim Raspberry Zero sind beide Micro-USB Schnittstellen für die Einspeisung geeignet.)


# Raspberry Pi Camera (V2.1)
[Offizielle Dokumentation](https://www.raspberrypi.org/documentation/hardware/camera/)

## Optik
Das Raspberry Pi Camera Modul besitzt eine integrierte Optik. Fabrikneu besitzt diese einen fixen Fokus bei ca. 500 mm, was für Makroaufnahmen denkbar ungeeignet ist. Glücklicherweise kann die Linse weiter aus dem Gehäuse gedreht werden um das zu ändern ([Anleitung](https://www.raspberrypi.org/blog/macro-photography-with-the-camera-board/)). Das kann von Hand bewerkstelligt werden, oder mit einem passenden [Tool](https://www.thingiverse.com/thing:1941802).