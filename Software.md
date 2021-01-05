# Idee
Grundsätzlich läuft das Programm in 3 Schritten ab:
* Suchbereich einschränken (Region of Interest)
* Konturen im ROI suchen
* Eigenschaften der Konturen berechnen

## Suchbereich einschränken
Um den Suchbereich einzuschränken wird das Ausgangsbild binarisiert und die grösste Fläche gesucht.
Es wird immer nur die grösste Fläche als Suchbereich verwendet, auch wenn mehrere Felder gefunden werden.

**Wichtig:** Der Suchbereich muss von einem schwarzen Rahmen umschlossen werden. Dieser wird danach nach einem fix einprogrammierten Wert abgeschnitten. Das Verhältnis Suchbereich-Rahmendicke darf also nicht variiert werden!

![Ausgangsbild](https://user-images.githubusercontent.com/72540369/103626884-1cd12500-4f3d-11eb-83c8-7db6a8ef2210.png)
![ROI suchen](https://user-images.githubusercontent.com/72540369/103626917-29557d80-4f3d-11eb-88d7-0478bf4f1065.png)

![ROI](https://user-images.githubusercontent.com/72540369/103626918-29ee1400-4f3d-11eb-8072-7ebac81a5281.png)

## Konturen im ROI suchen
Durch ein weiteres binarisieren des Suchbereichs können die darin enthaltenen Konturen gefunden werden.

![Konturen](https://user-images.githubusercontent.com/72540369/103628021-af25f880-4f3e-11eb-80b7-604f54126c80.png)

## Eigenschaften der Konturen berechnen
Von allen oben gefundenen Konturen werden nun folgende Eigenschaften berechnet:
* Schwerpunkt (x-/y-Koordinaten)
* Fläche
* Umfang
* Anzahl Punkte

Alle Eigenschaften (ausser Anzahl Punkte) werden mit dem Suchbereich normiert, um die Werte nicht abhängig der Grösse des Suchbereichs zu machen.

z.B.: Die Fläche jeder Kontur wird durch die Fläche des Suchbereichs geteilt. Somit liegt das Ergebnis immer zwischen 0..1 (die Alternative wäre die Fläche in Anzahl Pixel zu übergeben)

Diese Eigenschaften werden für verschiedene Umhüllungen ebenfalls für jede Kontur berechnet.

### Approximation
