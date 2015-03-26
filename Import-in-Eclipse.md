1. Code in ein Verzeichnis (z.B. refactoring/Dominion) auschecken
2. Eclipse starten
3. Als Workspace den übergeordneten Ordner (z.B. refactoring) wählen
4. New/Project/Java Project from Existing Ant Buildfile
5. build.xml wählen, Projektname = Verzeichnisname (z.B. Dominion) - das sorgt dafür, dass alle Daten des Projekts im Eclipse sichtbar sind
6. javax.crypto einbinden: Rechtsklick auf Projekt/Properties/Java Build Path/Libraries, Add Library, JRE System Library, Workspace Default JRE, Finish
7. Das Projekt sollte jetzt bauen