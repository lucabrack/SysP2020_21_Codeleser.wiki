**Dieses Programm wird bei jedem Start des Raspis automatisch ausgeführt. Es kann durch CTRL+C im Terminal beendet werden.**

Kann auf dem Raspi gestartet werden mit der Desktopverknüpfung:

`launch-com`

oder im Terminal mit:
```bash
bash /home/pi/Projekte/SysP2020_21_Codeleser/raspi/bash/launch-com
```

## Idee
In diesem Modus wartet das Programm unendlich lange auf eine ankommende Nachricht über die UART-Schnittstelle. Was dann passiert, steht auf der Seite [Kommunikation](https://github.com/lucabrack/SysP2020_21_Codeleser/wiki/Kommunikation) beschrieben.

Dies ist der eigentliche Modus für den Normalbetrieb. In diesem Modus kann der Roboter mit dem Raspi kommunizieren und eine Bildauswertung und anderes auslösen.