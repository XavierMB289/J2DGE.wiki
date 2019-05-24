This class gives you the ability to create **WINDOWS** notifications. I'm hoping I can figure out the code to do this on other operating systems.

### Public Classes
* Notify(): initializes the icon
* setIcon(Image): changes the icon from the default one
* WindowsNotify(String, String, String): Asks for a title, description, and tooltip to use on the windows notifications.

### Example(s):
```
Notify notify = new Notify();
notify.setIcon(window.getImage("customIcon"));
notify.WindowsNotify("Game Title", "Description of Achievement", "How to earn achievement");
```