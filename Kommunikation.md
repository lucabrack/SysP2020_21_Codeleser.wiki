Es kann auf verschiedene Weisen mit dem Raspberry Pi kommuniziert werden. Hier sind die Anleitungen zu den von mir empfohlenen Möglichkeiten:

# UART
Die wahrscheinlich wichtigste Kommunikationsschnittstelle stellt das [UART](https://de.wikipedia.org/wiki/Universal_Asynchronous_Receiver_Transmitter) dar. Über diese kommuniziert der Roboter mit dem Raspi.

Hardware-Technisch befindet sich diese Schnittstelle auf folgenden GPIO-Pins:
![UART Pins](https://www.electronicwings.com/public/images/user_images/images/Raspberry%20Pi/RaspberryPi_UART/Raspberry%20pi%203%20UART%20pins.png)

Achtet darauf, dass auch eine GND-Verbindung realisiert wird!

Folgende Parameter sind default-mässig eingestellt:
|Parameter|Wert|
|---------|---:|
|Baudrate|115200|
|Data bits| 8|
|Stop bits|1|
|Parity|None|
|Flow control|XON/XOFF|

Folgende Strings können als Befehle übertragen werden (alles kleingeschrieben):
|Befehl|Beschreibung|
|---------|---|
|ping|Dient zur Überprüfung der Verbindung. Programm antwortet mit `pong`.|
|shoot|Stösst die gesamte Bildverarbeitung an. Bild wird aufgenommen, ausgewertet und das Programm schickt die Bild-Informationen retour. In diesem Modus wird, um Zeit zu sparen, keine Bilder gespeichert.|
|save|Macht genau dasselbe wie "shoot", allerdings werden die Bilder auf dem Raspi gespeichert. Dieser Modus kann während der Testphase verwendet werden.|
|flash|Toggelt den GPIO 23 mit dem eine Beleuchtung gesteuert werden kann.|
|exit|Beendet das Programm|
|etwas anderes|Wird irgendetwas anderes als die definierten Befehle geschickt so passiert nichts und das Programm wartet auf die nächste Nachricht.|

Die Kommunikation kann ebenfalls über den PC vorgenommen werden. Dazu ein ['USB to TTL Serial Cable'](https://www.adafruit.com/product/954) benutzen.
Der PC erkennt das Raspi als COM-Schnittstelle. Die Nummer des COM-Ports über den Gerätemanager herausfinden (Suche nach Silicon Labs CP210x) und PuTTY starten. Serial anwählen und mit der richtigen COM-Port Nummer können die Befehle nun eingegeben und mit 'Enter' gesendet werden.

Hinweis: PuTTY zeigt die eingegebenen Befehle nicht an. Diese müssen also blind eingegeben werden.

![Raspi UART](https://www.tumfatig.net/20180701/access-raspberry-pi-3-uart-console-on-macos/rpi3-gpio/)

# Remote Access über VNC
1. Verbindet euer Raspberry Pi über HDMI mit einem Bildschirm, Maus und/oder Tastatur
2. Mit Smartphone einen Hotspot einrichten (eduroam funktioniert nicht)
3. Raspi einschalten und oben rechts WLAN einschalten bzw. euer WLAN-Netz auswählen
4. Das VNC-Symbol neben dem Bluetooth-Symbol drücken

![wlan](https://user-images.githubusercontent.com/72540369/103916925-5062a980-510d-11eb-923e-527f97bb5db8.PNG)

5. Ein Fenster öffnet sich. Die IP-Adresse notieren

![vnc_server](https://user-images.githubusercontent.com/72540369/103917060-7425ef80-510d-11eb-8273-6b0a1a1f9c69.PNG)

5. VNC-Viewer [downloaden](https://www.realvnc.com/en/connect/download/viewer/) und installieren
6. Laptop ebenfalls mit demselben WLAN wie Raspi verbinden
7. VNC-Viewer öffnen und die IP-Adresse eingeben. Fortsetzen beim nächsten Fenster wählen

![vnc_viewer](https://user-images.githubusercontent.com/72540369/103917369-d121a580-510d-11eb-8bcd-6faa7706ecc4.PNG)

8. Benutzername und Kennwort eingeben

 ![vnc_signin](https://user-images.githubusercontent.com/72540369/103916190-6c198000-510c-11eb-82fa-24afeb9f9e5e.PNG)
 
Solange mit dem gleichen Smartphone und dem gleichen Raspberry Pi die Verbindung hergestellt wird, sollte es klappen. Die IP-Adresse kann sich allerdings unter Umständen ändern. Falls das geschieht, müssen diese Schritte erneut ausgeführt werden.
