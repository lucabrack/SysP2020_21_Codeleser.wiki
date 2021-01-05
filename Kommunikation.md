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
Der PC erkennt das Raspi als COM-Schnittstelle. Die Nummer des COM-Ports über den Gerätemanager herausfinden und PuTTY starten. Serial anwählen und mit der richtigen COM-Port Nummer können die Befehle nun eingegeben und mit 'Enter' gesendet werden.

Hinweis: PuTTY zeigt die eingegebenen Befehle nicht an. Diese müssen also blind eingegeben werden.