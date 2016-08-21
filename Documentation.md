# Forux Documentation
## Game.java
```
Game game = new Game(String name, String version); // init

game.start(); // start the game
game.stop(); // stop the game
game.setPaused(boolean paused); // pause or unpause the game

String name = game.getName(); // get game name
String version = game.getVersion(); // get game version
boolean running = game.isRunning() // is game running
boolean paused = game.isPaused(); // is game paused

Window window = game.getWindow(); // get Window instance
Clock clock = game.getClock(); // get Clock instance
EventHandler handler = game.getEventHandler(); // get EventHandler instance
Settings settings = game.getSettings(); // get Settings instance
Logger logger = game.getLogger(); // get Logger instance
```

## Window.java
```
Window window = game.getWindow(); // get Window instance

window.setVisible(boolean visible); // show or hide window : Only use this after game.start()!
window.setSize(int width, int height); // set window size
window.setFullscreen(boolean fullscreen); // make window fullscreen or not
window.setLocation(int x, int y); // set window location
window.setFrameSize(int width, int height); // set size of screen

window.addScreen(Screen screen); // add screen
window.removeScreen(Screen screen) // remove screen by screen
window.removeScreen(int id) // remove screen by id
window.setCurrentScreen(Screen screen); // set current screen by screen
window.setCurrentScreen(int id); // set current screen by id

int screenCount = window.getScreenCount(); // get number of screens
boolean visible = window.isVisible(); // is window visible
boolean fullscreen = window.isFullscreen(); // is window fullscreen
Dimension size = window.getSize(); // get window size
Dimension frameSize = window.getFrameSize(); // get window-screen size
Point location = window.getLocation(); // get window location
List<Screen> screen = window.getScreens(); // get all screens
BufferedImage image = window.getImage(); // get current image

Game game = window.getGame(); // get Game instance
Screen screen = window.getCurrentScreen(); // get current Screen instance
Screen screen = window.getScreen(int id); // get screen by id
```