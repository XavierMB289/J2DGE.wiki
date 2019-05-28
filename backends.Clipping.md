Holds the methods and variables used for the manipulation of audio files.

Public Methods:
* Clipping(String): asks for the location of an audio file. Throws an error if it can't be found.
* play(): starts the audio clip.
* pause(): pauses the audio clip.
* restart(): restarts the audio clip.
* stop(): stops the audio clip.
* jump(long): sets the audio clip to the specified position and plays it.
* resetAudioStream(): resets the stream. Use when the clipping isn't working.

Example:
```
Clipping clip = window.AH.getClipping("./audio/meme.mp3");

clip.play();
```