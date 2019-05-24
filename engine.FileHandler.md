Allows you to get images from a github repo (not tested with other links)
### Public Methods
* FileHandler(String): Asks for a project name. Sets up and (possibly) creates a project directory
* FileHandler(String, String): Asks for a project name and a github link. Does the same thing.
* createDirectory(String): Creates a directory with the name given.
* download(String, String): takes in a filepath and a filename. Downloads a file from the internets and puts it in the project directory created by the constructor.

### Examples:
```
FileHander FH = new FileHandler("ExampleName", "GITHUB_LINK");
FH.createDirectory("exampleSubDirectory");
FH.download("GITHUB_FILEPATH", "FILENAME"); //since I called the createDirectory, it will put it in the "ExampleName/exampleSubDirectory"
```