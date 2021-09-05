The Python Graphics Set has been designed to make creating programs easy.

### Importing the PGS
We'll first start by importing the PGS.

Create a new file called `BasicWindow.py`. Copy the PGS folder you downloaded in the previous tutorial, and copy it to the same folder that your Python file is located.

So, for example, you could have the following file structure:
```
C:\Users\user\Documents\Python\
    ↳ PGS\
    ↳ BasicWindow.py
```
Okay! That's all sorted now. Finally, all we need to do is add the following to our file:
```py
from PGS import *
```
This is my preferred way of importing the PGS, as I don't like to prefix all of my PGS calls with `PGS.XX`. `import PGS` will work just fine, too, though!

### Creating our main game class
The PGS requires a centralised "main" game class to work. This class contains the initialize, update, and draw methods. While you may have drawing & update calls in other classes, they will all need to pass through this main class at some point.

Let's create this class!
```py
class BasicWindow(Game):
    def initialize(self):
        pass
    
    def update(self):
        pass

    def draw(self):
        pass
```
This is the basic structure of the main game class. This class **must** derive from the `Game` class to work. You do not need to include a constructor, as the initialize method is called when the game first starts anyway. If you do decide to include a constructor, it must look like this at a minimum:
```py
def __init__(self, width: int, height: int):
    super().__init__(width, height)
    # Define stuff here.
```
One thing to note is that you **must** call `super().__init__()` BEFORE you define any values. This is because the base class' constructor sets a few values of its own, and may overwrite values you set if you set them before calling it.

### Colouring our window
We're almost there!

Just to get a bit of colour into our program, we'll "colour the window". AKA, set the window clear color.

What is the window clear color? What does it do?

Every frame, the graphics card clears the window, before it starts to draw new objects to the screen. If it didn't clear the window, it would leave a trail of objects behind, and we don't want that! If you're drawing a 3D scene, or filling your screen with objects, you can just set this value to black. However, sometimes you'll want a snazzy colour as your background colour, and we can set this colour.

In your `initialize` method, add the following:
```py
self.clear_color = Colors.CORNFLOWER_BLUE
```
This will set our clear color to be a nice sky-blue colour.

A thing to note: You don't _have_ to set this value if you don't want to. It defaults to black if you don't set it.

### Running our program
The final thing we need to do is run our program.

At the bottom of your python file, put the following:
```py
if __name__ == "__main__":
    game = BasicWindow(1280, 720, "My basic window!")
    game.run(60)
```
We first initialise our game. We give it a width, height, and a title. Finally, we run our game, with a target FPS of 60. You can leave this blank if you want, to make the game run as fast as possible.

To _really_ make the game run as fast as possible, add `vsync=False` to the end of your constructor call, to make the game run as fast as your computer can handle.

If you don't know what vsync is, don't worry. You can leave this option enabled. If you want to know what vsync is, [this article](https://www.digitaltrends.com/computing/what-is-vsync/) should tell you.

### Wrapping up
If all has gone well, your window should look like this!
![Basic Window](https://rollbot.net/wp-content/uploads/2021/07/basic-window-e1626481353183.png)

If it doesn't, try going over the steps again.

If you're still stuck, your final code should look like this:
```py
from PGS import *


class BasicWindow(Game):
    def initialize(self):
        self.clear_color = Colors.CORNFLOWER_BLUE

    def update(self):
        pass

    def draw(self):
        pass


if __name__ == "__main__":
    game = BasicWindow(1280, 720, "My basic window!")
    game.run(60)
```

**You can find commented source code for this application [here!](https://github.com/ohtrobinson/PGS/tree/master/Examples/Tutorials/1 - BasicWindow.py)**

If that's all working, great job! You can now move on to the [next tutorial](https://github.com/ohtrobinson/PGS/wiki/Tutorial-2:-Drawing-Images-&-Sprites) if you'd like.