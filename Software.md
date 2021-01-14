Die Bildverarbeitungssoftware steht in 3 Abwandlungen zur verfügung:
* [Preview](https://github.com/lucabrack/SysP2020_21_Codeleser/wiki/BV-Modus-Preview)
* [Capture](https://github.com/lucabrack/SysP2020_21_Codeleser/wiki/BV-Modus-Capture)
* [Communication](https://github.com/lucabrack/SysP2020_21_Codeleser/wiki/BV-Modus-Communication)

# Idee
Grundsätzlich läuft das Programm in 3 Schritten ab:
* Suchbereich einschränken (Region of Interest)
* Konturen im ROI suchen
* Eigenschaften der Konturen berechnen

In welcher Form die Informationen vom Raspi ankommen und wie sie weiterverarbeitet werden können, ist auf der [Bild Infos](https://github.com/lucabrack/SysP2020_21_Codeleser/wiki/Bild-Infos) Seite beschrieben.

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
Die Kontur wird durch [https://de.wikipedia.org/wiki/Douglas-Peucker-Algorithmus](einen Algorithmus) approximiert. Während die gefundene Kontur aus einer Vielzahl von Punkten besteht, werden diese bei der Approximation auf die Ecken beschränkt. Dies kann benutzt werden um einfache Formen (wie Dreiecke, Vierecke, ...) zu unterscheiden.

![approximation](https://user-images.githubusercontent.com/72540369/103648063-8ad91480-4f5c-11eb-818a-e5a19911434f.png)

(Die approximiert mit einem fixen Wert, dieser reicht um den Stern richtig zu erkennen, ist aber zu grob für den Blitz. Bei einer zu feinen Einstellung werden zu viele Ecken erkannt)

### Konvexe Hülle
Bei der konvexen Hülle kann man sich vorstellen, dass ein Gummiband um die Kontur gelegt wird. Bildlich gesprochen werden "Einbuchtungen ausgefüllt".

![hülle](https://user-images.githubusercontent.com/72540369/103648064-8ad91480-4f5c-11eb-8d01-cd352ee188da.png)

### Kleinstes Rechteck
Die Kontur wird mit dem kleinsten möglichen Rechteck umschlossen. Wichtig zu bemerken ist, dass das Rechteck gerade im Raum steht (parallel zu x- bzw. y-Achse).

![rechteck](https://user-images.githubusercontent.com/72540369/103648065-8ad91480-4f5c-11eb-86ee-7d42db077865.png)

### Kleinstes Rechteck rotiert
Gleich wie oben, nur dass hier das Rechteck rotiert im Raum stehen kann.

![rechteck_rotiert](https://user-images.githubusercontent.com/72540369/103648067-8ad91480-4f5c-11eb-95da-f368310a6bb6.png)

### Kleinster Kreis
Schliesslich wird der kleinste umschliessende Kreis gezeichnet.

![kreis](https://user-images.githubusercontent.com/72540369/103648070-8b71ab00-4f5c-11eb-9bc0-4f4b062c3772.png)

## Weitere Infos
* [Contour Features](https://docs.opencv.org/3.4/dd/d49/tutorial_py_contour_features.html)