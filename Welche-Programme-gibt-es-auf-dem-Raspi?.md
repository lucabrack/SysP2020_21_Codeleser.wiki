# Communication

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



# Preview

Kann auf dem Raspi gestartet werden mit der Desktopverknüpfung:

`launch-preview`

oder im Terminal mit:
```bash
bash /home/pi/Projekte/SysP2020_21_Codeleser/raspi/bash/launch-preview
```

## Preview-Fenster
Es werden 2 Fenster geöffnet. Das eine ist das eigentliche Preview-Fenster:

![preview](https://user-images.githubusercontent.com/72540369/103652535-89f7b100-4f63-11eb-8b60-fa5ecc7bae6f.PNG)

Hier sehen wir ein Live-Bild (mit geringerer Auflösung!) der Kamera. Oben links befindet sich das gesamte Bild der Kamera mit dem eingezeichneten Suchbereich (falls gefunden). Rechts daneben die binarisierte Version, ebenfalls mit eingezeichnetem Suchbereich. Die unteren beiden Bilder sind vom gefundenen Suchbereich, rechts wiederum binarisiert. Hier werden die gefundenen Konturen eingezeichnet.

### Steuerung
Das Preview-Fenster kann über Tastenschläge gesteuert werden (das Fenster muss angeklickt sein).

| Taste         | Name | Funktion       | 
| ------------- |------|-------------| 
| q  |quit| Beendet das Programm. **Wichtig:** das Programm kann nicht mit dem 'x'-Button am Fenster beendet werden. | 
| c  |contours| Die gefundenen Konturen werden in den unteren Bildern eingezeichnet.      |
| a  |approximation|   Die gefundenen Konturen werden mit der Approximation eingezeichnet.    |
| h  |hülle| Die gefundenen Konturen werden mit der konvexen Hülle eingezeichnet.     |
| r  |rechteck| Die gefundenen Konturen werden mit dem kleinsten umschliessenden Rechteck eingezeichnet.      |
| b  |box| Die gefundenen Konturen werden mit dem kleinsten umschliessenden Rechteck (rotiert) eingezeichnet.       |
| k  |kreis| Die gefundenen Konturen werden mit dem kleinsten umschliessenden Kreis eingezeichnet.       |
| n  |nichts| In den unteren Bildern wird nichts eingezeichnet.       |

Der Focus-Wert der unter den Parametern dargestellt wird, zeigt wie scharf der Suchbereich ist. Je höher dieser Wert ist, desto schärfer ist das Bild.

**Vorsicht:** der Wert wird auch grösser, wenn das Bild an sich grösser ist.


# Capture

Kann auf dem Raspi gestartet werden mit der Desktopverknüpfung:

`launch-capture`

oder im Terminal mit:
```bash
bash /home/pi/Projekte/SysP2020_21_Codeleser/raspi/bash/launch-capture
```

## Idee
Im caputure-modus wird die gesamte Bildverarbeitung einmal durchlaufen. Ein Bild wird aufgenommen, ausgewertet und danach gespeichert. Das Programm beendet sich danach selbst.

Die gespeicherten Bilder und erhaltenen Informationen findet ihr dann im Ordner:
`/home/pi/Projekte/SysP2020_21_Codeleser/raspi/debug`

Mehr dazu auf der Seite Debugging.

Im Gegensatz zum Live-Preview geschieht das ganze mit voller Auflösung. Die Idee ist, dass das im Preview-Modus beobachtete Verhalten so validiert werden kann.