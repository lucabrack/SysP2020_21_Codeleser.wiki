Es kann auf verschiedene Weisen mit dem Raspberry Pi kommuniziert werden. Hier sind die Anleitungen zu den von mir empfohlenen Möglichkeiten:

## UART
Die wahrscheinlich wichtigste Kommunikationsschnittstelle stellt das [UART](https://de.wikipedia.org/wiki/Universal_Asynchronous_Receiver_Transmitter) dar. Über diese kommuniziert der Roboter mit dem Raspi.

Hardware-Technisch befindet sich diese Schnittstelle auf folgenden GPIO-Pins:
![UART Pins](https://www.electronicwings.com/public/images/user_images/images/Raspberry%20Pi/RaspberryPi_UART/Raspberry%20pi%203%20UART%20pins.png)

Achtet darauf, dass auch eine GND-Verbindung realisiert wird!

Folgende Parameter sind default-mässig eingestellt:
|Parameter|Wert|
|---------|---:|
|Baudrate|9600|
|Data bits| 8|
|Stop bits|1|
|Parity|None|
|Flow control|XON/XOFF|

Folgende Strings können als Befehle übertragen werden (alles kleingeschrieben):
|Befehl|Beschreibung|
|---------|---|
|ping|Dient zur Überprüfung der Verbindung. Programm antwortet mit `pong`.|
|shoot|Stösst die gesamte Bildverarbeitung an. Bild wird aufgenommen, ausgewertet und das Programm schickt die Bild-Informationen retour.|
|flash|Toggelt den GPIO 23 mit dem eine Beleuchtung gesteuert werden kann.|
|exit|Beendet das Programm|
|etwas anderes|Wird irgendetwas anderes als die definierten Befehle geschickt so passiert nichts und das Programm wartet auf die nächste Nachricht.|

Die Kommunikation kann ebenfalls über den PC vorgenommen werden. Dazu ein ['USB to TTL Serial Cable'](https://www.adafruit.com/product/954) benutzen.
Der PC erkennt das Raspi als COM-Schnittstelle. Die Nummer des COM-Ports über den Gerätemanager herausfinden (Suche nach Silicon Labs CP210x) und PuTTY starten. Serial anwählen und mit der richtigen COM-Port Nummer können die Befehle nun eingegeben und mit 'Enter' gesendet werden.

Hinweis: PuTTY zeigt die eingegebenen Befehle nicht an. Diese müssen also blind eingegeben werden.

![Raspi UART](https://www.tumfatig.net/20180701/access-raspberry-pi-3-uart-console-on-macos/rpi3-gpio/)

## SSH
Wie oben bereits beschrieben können über UART nur die definierten Befehle gesendet werden. Um auf das Raspi und seine Desktop-Umgebung zugreifen zu können, muss eine SSH Verbindung hergestellt werden. Dazu müssen sich das Raspi und der PC im gleichen Netzwerk befinden. Zusätzlich muss der PC in der Lage sein, das Raspi in diesem Netzwerk zu finden. So unglaublich es klingt, benötigen wir hierzu Apple-Software! Auf einem Windows PC muss nämlich der [Bonjour Print Service](https://support.apple.com/kb/DL999?locale=en_US) installiert sein.

Für die eigentliche Verbindung gibt es dann 2 Möglichkeiten

### Micro-USB (nur bei Raspi Zero möglich)
Steckt das Micro-USB Kabel auf dem Raspi bei Port USB (nicht PWR IN) ein. Das Board muss nicht zusätzlich gespeist werden.
![](https://miro.medium.com/max/1400/1*3c-LB7bViYj340J63R-nUA.jpeg)

### WLAN
Das Raspi und euer PC müssen sich im gleichen Netzwerk befinden. Am besten geht dies wenn man mit dem Laptop, oder mit einem Smartphone einen WLAN-Hotspot einschaltet. Das Raspi muss man jedoch noch an diesem WLAN anmelden (also einmal über USB verbinden). Es dürfen sich nicht mehr als ein Raspberry Pi im gleichen Netz befinden, da alle denselben Hostnamen haben.

Die Verbindung kann bei beiden Varianten über den Command Prompt getestet werden mit dem Befehl:

`ping raspi`

oder

`ping raspi.local`

### VNC

Wenn das funktioniert, kann man über einen [VNC-Client](https://www.realvnc.com/en/connect/download/viewer/) auf das Raspi zugreifen.
Auch bei der VNC Server-Adresse einfach `raspi` oder `raspi.local` eingeben.