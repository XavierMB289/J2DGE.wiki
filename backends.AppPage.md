This is an abstract class that is used for the creation of engine.Window.pages and engine.Window.EH.events.

Public Variables:
* ID: holds the ID of the child class. The ID is the name of the class.

Public Methods:
* AppPage(): makes the ID, camelCase.
* abstract paint(Graphics2D): allows the customization of painted items
* abstract update(): allows for updates to be made to the painted items
* getID(): returns the ID of the child class