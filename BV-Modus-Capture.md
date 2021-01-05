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
