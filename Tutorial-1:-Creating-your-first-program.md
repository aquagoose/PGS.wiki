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
