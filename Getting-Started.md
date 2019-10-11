Okay, to get started, you will need:
* Eclipse (Or any other java IDE)
* The newest version of this project downloaded onto your computer
* A little experience with code (or CTRL+C and CTRL+V)

There are 2 ways to do this. The first way shown will be as an external project. The second way that is shown will be importing the project.

### External Project Steps (JAR Files):
1. Open up eclipse and start a new project. Name it whatever you want (please dont actually name it "whatever you want").
2. Right click on your project and select `Properties`
3. Click on `Java Build Path` on the left hand side and find the tab labeled `Libraries`
4. Click on `Add External JARs...` and navigate to the project file (You want the *.JAR file)
5. Click on `Apply and Close`! You should be able to use the project now!

### Internal Project Steps (src File):
1. Open up eclipse and select `File > Import...`
2. Click on `General > Existing Projects into Workspace...`
3. Select `Browse` and navigate to the SRC file you downloaded.
4. Click on the project `GameEngine` and click `Finish`
5. Complete steps 1 and 2 above.
6. Click on `Projects`, and click on `Add...`

## Code:
To begin, create a package and a class (for the time being, name them "main" and "Main" respectively). In the class file, extend Window (window.Window). Now you are able to start coding your game. Now, create the starting function (public static void main) and inside it create a new instance of your class. In your class' constructor, put `super("Generic Name", null)`. Below that, place the line `setWindowSize(new Dimension(300, 300))`. Below that, place call the function `setVisible()` and now you have a window! Below is a representation of the code used.

```

public class Main extends Window{
  public Main(){
    super("Generic Name", null);
    setWindowSize(new Dimension(300, 300));
    setVisible();
  }
  public static void main(String[] args){
    new Main();
  }
}

```

### Side-notes:
When the coffeeDev.credit AppPage finishes, the currentPage variable of engine.Window automatically sets to "mainMenu". It will paint the AppPage called MainMenu, located at pages.MainMenu.

Next: [Changing Pages and Debugging](https://github.com/XavierMB289/java2DGameEngine/wiki/Changing-Pages-and-Debugging)