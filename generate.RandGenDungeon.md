This is used to create randomly generated dungeons.

Public Variables:
* boolean FINISH_SETUP: Tells whether or not the creation of the map is finished.

Public Methods:
* RandGenDungeon(int[], boolean): Asks for {width of map, height of map, width of each room, height of each room} and a boolean. The boolean tells whether or not the program should force at least one door for every room.
* generateDungeon(): returns a String[] of the map. Creates a dungeon using the data provided in the constructor.