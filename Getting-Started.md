Okay, to get started, you will need:
* Eclipse (Or any other java IDE)
* The newest version of this project downloaded onto your computer
* A little experience with code (or CTRL+C and CTRL+V)

There is only one tested way that this project works. See below:

### Internal Project Steps (src File):
1. Open up eclipse and select `File > Import...`
2. Click on `General > Existing Projects into Workspace...`
3. Select `Browse` and navigate to the SRC file you downloaded.
4. Click on the project `GameEngine` and click `Finish`
5. Right Click on the Project you want to use the J2DGE on
6. Select Properties at the bottom. Then click the Java Build Path option
7. Click on `Projects`, and click on `Add...`

## Code:
To begin, create a package and a class (for the time being, name them "main" and "Main" respectively). In the Initializer, create a new GameEngine variable and .preInit() it. Then, you will want to create a Map<String, Object>. This is your config item. The Config items that are needed are "FRAME_TITLE" (String) and "EXIT_KEY" (KeyEvent.VK_...). The "IMG_WIDTH" and "IMG_HEIGHT" are not necessary to add. Then, you will need to addConfig(config), set the resolution you want, init(), and finally postInit(). It should look a little something like this:

```

public class Main{
  public Main(){
    GameEngine ge = new GameEngine();
    ge.preInit();
    Map<String, Object> config = new HashMap<>();
    config.put("FRAME_TITLE", "Factory Game");
    config.put("EXIT_KEY", KeyEvent.VK_ESCAPE);
    ge.addConfig(config);
    ge.setFullscreen();
    ge.init();
    ge.postInit();
  }
  public static void main(String[] args){
    new Main();
  }
}

```

### Side-notes:
You will need to also create a package in your project called "pages". In that, create a class called "MainMenu" that extends GameScreen.

Next: [Changing Pages and Debugging](https://github.com/XavierMB289/java2DGameEngine/wiki/Changing-Pages-and-Debugging)