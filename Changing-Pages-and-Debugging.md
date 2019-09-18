# Creating a new AppPage and Debugging
Now that you've read and understood how to create a basic Window, now we're going to show you how to create an AppPage and enable debug mode. In order to do this, you'll need:

* To complete the Getting Started page
* A basic understanding of code (or, once again, CTRL+C/CTRL+V)

### Creating an AppPage

Now, in order to get started with this, within the _/src/_ directory, create a new directory called _/pages/_. Now, within this newly created _/pages/_ directory, create a new class called `MainMenu.java` (spelled just like that). Now have that class extend `AppPage`. Have the IDE autopopulate the constructor. Now, with the newest version, you'll have to call `super.init()` within the `init` method. The resulting class should look like this:
```
public class MainMenu extends AppPage {

	public MainMenu(Window win) {
		super(win);
	}

	@Override
	public void init() {
		super.init();
	}

	@Override
	public void paint(Graphics2D g) {
		
	}

	@Override
	public void update(double delta) {
		
	}

}
```

Now, draw some graphics, run the code, and watch the magic happen

### Debugging

It's really easy. All you have to do it export the project into a jar, and run that JAR with the command `java -jar PATH_TO_JAR -debug=1` in Command Prompt.

PREVIOUS PAGE: [Getting Started](https://github.com/XavierMB289/java2DGameEngine/wiki/Getting-Started)