This is used in conjunction with engine.Window.EH.addEvent() in order to create dialog boxes. This is self closing.

Public Methods:
* DialogBox(Window, String, Color[]): asks for the window element, a string of text that you want to show, and the background and foreground colors.
* paint(Graphics2D), update(): **DONT CALL THESE**, unless you're not using them in the EventHandler.

Example:
```
window.EH.addEvent(new DialogBox(window, "This is an example text for an example textbox", new Color[]{Color.RED, Color.BLACK}));
```