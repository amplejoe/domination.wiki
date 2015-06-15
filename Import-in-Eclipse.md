1. Clone (e.g. via Sourcetree)
3. Switch to development branch (Sourcetree: activate Git Flow & switch to development branch)
4. Start Eclipse: New -> Project -> From Existing Ant Build File
5. Select build.xml, projektname = directoryname (e.g. domination) - ensures that all project data is visible in eclipse
6. Add System Library (Properties -> Java Build Path -> Add Library...)
7. Add junit tests to source folders: rightclick on tests/junit -> Build Path -> Use As Source Folder
8. Add Junit 4.12 from lib folder to libraries: rightclick on lib/junit-4.12.jar -> Build Path -> Add To Build Path
9. Add Domination to source folders (circumvents "map directory not found" error): rightclick on game/Domination -> Build Path -> Use As Source Folder 
10. If launching project still fails (e.g. game.jpg not found) go to the console and run ant to build domination (available: http://ant.apache.org/)