## Failed to enable connection: Out of Resources

![OutOfResources](https://user-images.githubusercontent.com/72540369/106872872-1963c180-66d4-11eb-9047-299a29595710.PNG)

**Tritt auf wenn:** Ein BV-Programm (capture, communication, preview) gestartet wird.

**Grund für Fehler:** Es wird versucht mehrere BV-Programme gleichzeitig laufen zu lassen.

**Behebung:** Alle ungewollten BV-Programme schliessen und nur das starten, das auch benötigt wird. Evtl. Raspi neu starten. ACHTUNG: bei jedem Neustart wird automatisch das BV-Programm [communication](https://github.com/lucabrack/SysP2020_21_Codeleser/wiki/Welche-Programme-gibt-es-auf-dem-Raspi%3F) gestartet. Dieses zuerst schliessen, wenn ein anderes gestartet werden will. 




## error: Your local changes to the following files would be overwritten by merge

![error_update_code](https://user-images.githubusercontent.com/72540369/110496758-1a827700-80f6-11eb-92ad-34b22613eefa.png)

**Tritt auf wenn:** Der Code über das 'update-code' Script auf den neusten Stand gebracht werden soll.

**Grund für Fehler:** Lokale Änderungen am Repo werden nicht richtig rückgängig gemacht.

**Behebung:** Die lokalen Änderungen (es gibt immer welche, auch wenn ihr nichts am Programm geändert habt) müssen rückgängig gemacht werden. Öffnet ein Terminal und gebt folgende Befehle ein:
```bash
cd /home/pi/Projekte/SysP2020_21_Codeleser
git reset --hard
```
Danach könnt ihr das 'update-code' Script wieder normal benutzen. Mit dem neusten Stand des Codes (09. März) wurde dieses Problem.




## error: PiCameraError: Camera is not enabled

![error_enabled](https://user-images.githubusercontent.com/72540369/117818813-4098d480-b269-11eb-841a-983fe0780e45.png)

**Tritt auf wenn:** Ein BV-Programm (capture, communication, preview) gestartet wird.

**Grund für Fehler:** Das Raspi hat keine Verbindung zur Kamera. Die Kamera ist nicht richtig angeschlossen.

**Behebung:** Flachbandkabel der Kamera überprüfen. Das ganze sollte aussehen wie im Bild unten:

![anschluss_kamera](https://user-images.githubusercontent.com/72540369/117820019-6d99b700-b26a-11eb-950f-eea3bfbe0c73.jpg)
