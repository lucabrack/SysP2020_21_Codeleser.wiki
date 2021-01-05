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
| s  |save| Speichert die Pamater-Fenster eingestellten Werte im config-File.  |
| c  |contours| Die gefundenen Konturen werden in den unteren Bildern eingezeichnet.      |
| a  |approximation|   Die gefundenen Konturen werden mit der Approximation eingezeichnet.    |
| h  |hülle| Die gefundenen Konturen werden mit der konvexen Hülle eingezeichnet.     |
| r  |rechteck| Die gefundenen Konturen werden mit dem kleinsten umschliessenden Rechteck eingezeichnet.      |
| b  |box| Die gefundenen Konturen werden mit dem kleinsten umschliessenden Rechteck (rotiert) eingezeichnet.       |
| k  |kreis| Die gefundenen Konturen werden mit dem kleinsten umschliessenden Kreis eingezeichnet.       |
| n  |nichts| In den unteren Bildern wird nichts eingezeichnet.       |

## Parameter-Fenster
In diesem Fenster können verschiedene Parameter zum binarisieren des Bildes eingestellt werden. Die Änderungen sind live im Preview-Bild beobachtbar. Änderungen können mit Drücken der s-Taste auf der Tastatur gespeichert werden.

![parameters](https://user-images.githubusercontent.com/72540369/103652533-895f1a80-4f63-11eb-905f-91e566e2e2e6.PNG)

| Parameter        |  Funktion       | 
| ------------- |-------------| 
| blur_full  | Median-Filterkonstante für das Ausgangsbild. Bild wird mehr gefiltert bei höheren Werten. | 
| block_full | Bestimmt die Menge der umliegenden Pixel für die Binarisierung des Ausgangbildes.  |
| const_full | Bestimmt den Schwellwert für die Binarisierung des Ausgangbildes.      |
| blur_roi   | Median-Filterkonstante für den Suchbereich. Bild wird mehr gefiltert bei höheren Werten. | 
| block_roi  | Bestimmt die Menge der umliegenden Pixel für die Binarisierung des Suchbereiches.  |
| const_roi  | Bestimmt den Schwellwert für die Binarisierung des Suchbereiches.      |

Der Focus-Wert der unter den Parametern dargestellt wird, zeigt wie scharf der Suchbereich ist. Je höher dieser Wert ist, desto schärfer ist das Bild.

**Vorsicht:** der Wert wird auch grösser, wenn das Bild an sich grösser ist.

## Weitere Informationen
* [Median Filter](https://docs.opencv.org/master/d4/d13/tutorial_py_filtering.html)
* [Binarisieren](https://scikit-image.org/docs/0.12.x/auto_examples/segmentation/plot_threshold_adaptive.html)
