Drawing images & sprites is one of the most basic things you need to be able to create games. Please note for the rest of the tutorial I will be referring to images as "textures".

All sprite & texture drawing is done with the `SpriteDrawer` class. You will make extensive use of this class while using the PGS.

In our `initialize()` method, create a new instance of the SpriteDrawer class. Make sure it's an attribute the rest of the class can access.
```py
self.sprite_drawer = SpriteDrawer()
```
## Creating textures & vectors
Before we can draw textures or sprites to the screen, we need to be able to create textures & vectors.
### Creating a texture
You can create a texture like this: `Texture(image_path)`. You can find the image path by right-clicking on the image file you want to use, find "location", and add the image file name to the end of it (including the file type).

For example:
```py
self.texture = Texture(r"C:\Users\user\Pictures\picture.png") # The "r" before the path is key, if you're using backslashes in your path.
```
That's all you need to do to create a texture!

### Creating a vector
Vectors are used extensively to position things on-screen. In fact, they're used _exclusively_ to position things on screen. Therefore, you need to know how to use them.

We use the `Vector2` class to create these vectors. You can create a Vector2 like this: `Vector2(x, y)`

For example:
```py
self.vector = Vector2(200, 324.5)
```

Now that we've learned how to do that, we can do one of two things. Let's go through both of them.