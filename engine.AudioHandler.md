Handles the creation and retrieving of audio "Clippings". This can be used through engine.Window.

Public Methods:
* getClipping(String): asks for a location of the Clipping to retrieve.
* loadClippings(String): asks for a directory. Loads all audio files from directory.

Example:
```
window.AH.getClipping("C:\\taco.mp3");
window.AH.getClipping("./audio/bg/audio1.mp3");
```