# Info String vom Raspberry Pi

Die Informationen des Bildes werden in einem einzigen, langen String versendet. Die einzelnen Infos sind mit Kommas getrennt und kommen in folgender Reihenfolge daher:

* Position Suchbereich
* Grösse Suchbereich
* Fokus Suchbereich
* Anzahl gefundener Formen im Suchbereich
* Alle gefundenen Formen mit folgenden Informationen:
  * Form (Kreis, Quadrat, Dreieck, Kreuz)
  * X-Position
  * Y-Position

Die Position des Suchbereichs ist in x- und y-Position aufgeteilt, wobei x die horizontale und y die vertikale Position anzeigt. Beide sind von 0 bis 255 skaliert. Die Position (0/0) befindet sich in der linken oberen Ecke und (255/255) in der rechten unteren. Diese beiden Zahlen sollten möglichst 128 sein, da dann der Suchbereich am ehesten in der Mitte ist. Die Grösse des Suchbereichs ist ebenfalls von 0 bis 255 skaliert. Ist die Grösse 255 so würde das bedeuten, dass die Fläche des Suchbereichs gleich gross ist wie die Fläche des gesamten Bildes. Dieser Wert sollte zwischen 5 und 15 liegen, ist jedoch davon abhängig, wie gross euer Arbeitsabstand ist. Der Fokus ist keine Zahl die physikalisch einfach zu erklären ist. Er ist von Code zu Code unterschiedlich und besser je höher die Zahl ist. Versucht einfach einen möglichst hohen Fokus zu erzielen.

Die Anzahl gefundener Formen sollte immer 100 betragen. Die Formen sind folgendermassen aufgeteilt:
* 0 == Kreis
* 1 == Quadrat
* 2 == Dreieck
* 3 == Kreuz

Die Positionen der Formen sind ebenfalls von 0 bis 255 skaliert.

## Senden von Befehlen

Euer Java-Programm soll die Befehle über eine serielle Schnittstelle an das Raspi senden können (Befehle und Schnittstellenparameter findet ihr [hier](https://github.com/lucabrack/SysP2020_21_Codeleser/wiki/Wie-kommuniziere-ich-mit-dem-Raspi%3F)). Achtet darauf, dass jeder Befehl am Ende ein '\r' enthält. Dieser Endzusatz zeigt dem Raspi an, dass der Befehl beendet ist (beim PuTTY wird dieser automatisch mitgeschickt, wenn man Enter drückt). 

## Bespielprogramm zur Organisation der Daten

Die Informationen kommen in einem langen String an. Diese Daten müssen in ein 2D-Array umgewandelt werden. Mit folgendem Code ist dies machbar:

Zeichen werden empfangen mit:

```java
int n = 0;
byte[] buf = new byte[1024];
if (in.available() > 10) {
    while (in.available() > 1) {
        sample = true;
        byte b = (byte) in.read();
        int i = 0;
        while (b != 10) {
            System.out.print((int)b);
            System.out.print(" ");
            buf[i++] = b;
            b = (byte) in.read();
        }
    }
}
```

dann wird ein zweidimensionales Array gefüllt mit:

```java
public static int[][] decode(byte[] buf) {
    int codeX = buf[0];
    int codeY = buf[1];
    int codeSize = buf[2];
    int codeFocus = buf[3];
    int nofContours = buf[4];
             
    int[][] arr = new int[nofContours][3];
    for (int i = 0; i < nofContours; i++) {
        arr[i][0] = buf[5 + i * 3];
        arr[i][1] = buf[6 + i * 3];
        arr[i][2] = buf[7 + i * 3];
    }
    return arr;
}
```

