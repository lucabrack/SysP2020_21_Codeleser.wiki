### Failed to enable connection: Out of Resources

![OutOfResources](https://user-images.githubusercontent.com/72540369/106872872-1963c180-66d4-11eb-9047-299a29595710.PNG)

**Tritt auf wenn:** Ein BV-Programm (capture, communication, preview) gestartet wird.

**Grund für Fehler:** Es wird versucht mehrere BV-Programme gleichzeitig laufen zu lassen.

**Behebung:** Alle ungewollten BV-Programme schliessen und nur das starten, das auch benötigt wird. Evtl. Raspi neu starten. ACHTUNG: bei jedem Neustart wird automatisch das BV-Programm [communication](https://github.com/lucabrack/SysP2020_21_Codeleser/wiki/BV-Modus-Communication) gestartet. Dieses zuerst schliessen, wenn ein anderes gestartet werden will. 