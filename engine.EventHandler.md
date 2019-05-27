This class is used to create game events. You can call it through the LINK HERE FOR WINDOW class.

### Public Methods:
* EventHandler(): initializes ArrayLists
* addEvent(AppPage): Adds either a Dialog box, or a custom AppPage to the events list
* addDestroy(AppPage): If the page exists in the events list, it destroys it
* AddTimedEvent(AppPage, int): Asks for an AppPage and a time in milliseconds. Immediately starts a timer, then adds the page to the events list when the timer reaches 0.
* nextEvent(): Starts the next event
* paintCurrentEvent(Graphics2D): paints the current event
* updateCurrentEvent(): updates the current event
* run(): **DO NOT CALL THIS METHOD**

### Example:
```
window.EH.addEvent(DIALOG_BOX);
window.EH.addEvent(CUSTOM_APPPAGE);
```