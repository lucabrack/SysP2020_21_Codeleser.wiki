Um die Bedienung des Raspis zu vereinfachen, steht euch das [Kommunikations Tool](https://github.com/lucabrack/SysP2020_21_Codeleser/releases) zu Verfügung. Ladet die .exe-Datei herunter indem ihr 'verify_code.exe' anklickt. Euer Browser und Windows werden euch davor warnen, dass es sich um einen Virus handeln könnte. Ignoriert diese und wählt, wenn nötig, 'Weitere Informationen' und dann 'Trotzdem ausführen'.

![trotzdem_ausfuhren](https://user-images.githubusercontent.com/72540369/116852609-ef4b6e00-abf4-11eb-8949-bc889f3edddd.png)

Das Tool hat 3 wesentliche Funktionen:


### Serielle Kommunikation

<img src="https://user-images.githubusercontent.com/72540369/116853995-3f2b3480-abf7-11eb-8c38-c43964fab8ca.PNG" width="500">

Die obersten zwei Zeilen des Tools dienen der seriellen Kommunikation mit dem Raspi. Ihr könnt dies anstatt PuTTY benutzen. Stellt sicher, dass euer Raspi [über UART](https://github.com/lucabrack/SysP2020_21_Codeleser/wiki/Wie-kommuniziere-ich-mit-dem-Raspi%3F) mit eurem PC verbunden ist und auf dem Raspi das [Communication Programm](https://github.com/lucabrack/SysP2020_21_Codeleser/wiki/Welche-Programme-gibt-es-auf-dem-Raspi%3F) läuft!

Stellt danach die richtige COM-Schnittstelle ein und drückt auf Senden. Der Befehl der im gleichnamigen Kästchen steht, wird nun zum Raspi geschickt. Probiert zuerst den 'ping'-Befehl aus, um die Kommunikaton zu testen. Im Antwort-Feld seht ihr was das Raspi zurückschickt, oder evtl. Fehler. Das Programm wartet nach dem Senden bis zu 10 Sekunden auf eine Antwort. In dieser Zeit zeigt Windows an, dass das Programm abgestürzt ist. Das ist **nicht der Fall!** Wartet einfach die 10 Sekunden.  

Falls das funktioniert hat und das Wort pong bei der Antwort erscheint, könnt ihr als nächstes den Befehl 'save' ausprobieren. Mit diesem Befehl wird ein Bild aufgenommen und verarbeitet. Die im Code enthaltenen Informationen werden dann in einem langen String zurückgeschickt und erscheinen ebenfalls im Antwort-Feld. Dies kann etwa so aussehen:

<img src="https://user-images.githubusercontent.com/72540369/116880039-c7beca80-ac21-11eb-9375-47be65fe10dd.PNG" width="500">

Folgende weitere Antworten können auftreten:
* "could not open port 'COMx': ... " => Falscher COM-Port ausgewählt
* "Keine Antwort erhalten!" => Überprüfe UART-Verbindung, COM-Port und das auf dem Raspi das Communication-Programm läuft.
* "4 0 4" => Die Kommunikation hat funktioniert. Auf dem Bild wurde jedoch kein Code gefunden.
* Drei Zahlen zwischen 0 und 255 => Auf dem Bild wurde ein Code gefunden, jedoch ist die Grösse des gefundenen Codes zu gross oder klein. Die ersten beiden Zahlen zeigen an wo sich der Code auf dem befindet (x- und y-Position). Die Dritte Zahl zeigt die Grösse an. Diese sollte sich zwischen 5 und 15 befinden. Falls ihr euch sicher seid, dass die Bildaufnahme so passt und die Grösse ausserhalb dieser Grenzen befindet, könnt ihr euch bei mir melden.


### Code generieren

Aus dem Info String den ihr vom Raspi erhalted, kann der Code wiederhergestellt werden. Wenn das Antwort-Kästchen mit einem gültigen String gefüllt ist, kann mit dem Button "Code generieren" ein Abbild des Codes gezeichnet werden. Mit diesem Kann kontrolliert werden, ob die Bildverarbeitung die Formen richtig identifiziert.

![02_roi](https://user-images.githubusercontent.com/72540369/116880765-b0341180-ac22-11eb-85c3-fa3c1b83236c.png)
<img src="https://user-images.githubusercontent.com/72540369/116880798-b924e300-ac22-11eb-984f-96f3464aad1c.png" width="500">


### Bilder vom Raspi holen

Mit dem 'save' Befehl werden die Bilder auf dem Raspi gespeichert. Es werden maximal 10 Bilder gespeichert. Bei jedem neuen wird das älteste gelöscht. Die Bilder können mit dem Tool auf den PC geholt werden. Damit dies funktioniert muss der PC im Netzwerk sein wie das Raspi. Wenn ihr [mit dem VNC-Viewer auf das Raspi zugreifen](https://github.com/lucabrack/SysP2020_21_Codeleser/wiki/Wie-kommuniziere-ich-mit-dem-Raspi%3F) könnt, dann erfüllt ihr alle Voraussetzungen.

Füllt im Tool dieselbe IP-Adresse ein, die ihr auch beim VNC-Server auf dem Raspi seht. User und Passwort stimmen, falls ihr nichts geändert habt. Dann drückt auf 'Debug Bilder holen'. 

<img src="https://user-images.githubusercontent.com/72540369/103917060-7425ef80-510d-11eb-8273-6b0a1a1f9c69.PNG" width="500">
<img src="https://user-images.githubusercontent.com/72540369/116883664-25551600-ac26-11eb-9a5f-cae51d976db1.png" width="500">