## Public Variables
All the publicly usable variables are:
* `final String[] args`: allows you to make custom argument checks (the builtin one being: `-debug=DEBUG_LEVEL_NUM`
* `int WIDTH, HEIGHT`: These represent the WIDTH/HEIGHT of the window and are only set after calling `setVisible()`
* `Rectangle WINDOW_RECT, TOP_RECT, BOTTOM_RECT`: WINDOW holds the whole window as a rect, TOP only holds the top, and BOTTOM only holds the bottom.
* `int W12, H12`: 1/12 of the WIDTH/HEIGHT variables
* `EventHandler EH`: Allows the addition of events in your programs
* `AudioHandler AH`: Audio Handling.
* `Functions functions`: custom functions used throughout the library. Please use them as needed as well.
* `ArrayList<AppPage> pages`: allows you to add your own pages to the pool.
* `String currentPage`: allows you to set the currently displayed page.
* `ArrayList<ImageItem> images`: a collection of all the image files stored inside the folder you make called `img`.

## Public Methods/Functions
This is a list of all the publicly available methods.
* `Window(String, String[])`: Takes in a name, and the set of arguments passed through main(String[] args)
* `setFullscreen()`: sets the window to fullscreen
* `setWindowSize(Dimension)`: sets the size of the window to the dimension
* `changeLocation(int, int)`: **adds** the given ints to the x and y values of the window respectively
* `addMouseListen, addMouseMotionListen, addMouseWheelListen, addComp`: takes in and adds the appropriate components to the jframe.
* `setMenuBar(JMenuBar)`: allows the addition of a menu bar to the window
* `setVisible()`: finishes the creation of the window
* `stop()`: stops all processes and shuts down the program.
* `run, paint, update`: **although it is public, do not call this function!**
* `drawCenteredString(Graphics2D, String, Rectangle)`: Draws the string in the middle of the rectangle
* `drawCenteredImage(Graphics2D, Image, Rectangle)`: Draws the images in the middle of the rectangle
* `addFont(int, String)`: adds an uninstalled font to the program. Takes in an int of Font.FONT_FORMAT, and a String of fontPath
* `getImage(String)`: gets the image from the arraylist based on name.