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
* Form (Kreis, Quadrat, Dreieck, Kreuz)
* X-Position
* Y-Position

Die X/Y-Positionen werden mit dem Suchbereich normiert, um die Werte nicht abhängig der Grösse des Suchbereichs zu machen. Die Werte befinden sich alle zwischen 0 und 255 was mit einem Byte codierbar ist. So läuft die serielle Kommunikation schneller ab, da mit jedem Senden ein Wert übertragen werden kann.

### Ist die Kontur ein Kreis?
Um festzustellen, ob es sich bei der Kontur um einen Kreis handelt, wird die Fläche der Kontur mit der Fläche des kleinsten umschliessenden Kreis verglichen. Falls die beiden Flächen ungefähr gleich gross sind, handelt es sich bei der Kontur um einen Kreis.

![kreis](https://user-images.githubusercontent.com/72540369/103648070-8b71ab00-4f5c-11eb-9bc0-4f4b062c3772.png)

### Ist die Kontur ein Quadrat?
Ähnlich wie beim Kreis wird die Kontur hier mit dem kleinsten umschliessenden Rechteck verglichen. Sind wiederum beide Flächen gleich, so handelt es sich um ein Quadrat.

![rechteck_rotiert](https://user-images.githubusercontent.com/72540369/103648067-8ad91480-4f5c-11eb-95da-f368310a6bb6.png)

### Ist die Kontur ein Dreieck oder ein Kreuz?
Jetzt kann es sich bei der Kontur nur noch um ein Dreieck oder ein Kreuz handeln. Um diese zwei Formen zu unterscheiden, wird der Umfang der Kontur mit dem Umfang der konvexen Hülle verglichen. Beim Dreieck sind die beiden Umfänge identisch während sich die des Kreuzes unterscheiden.

![hülle](https://user-images.githubusercontent.com/72540369/103648064-8ad91480-4f5c-11eb-8d01-cd352ee188da.png)


## Weitere Infos
* [Contour Features](https://docs.opencv.org/3.4/dd/d49/tutorial_py_contour_features.html)