## Prerequisites
Before installing the PGS, you must have the following:
* Python 3.9 or above (I have not tested earlier versions)
* pip
* Microsoft Windows 7 or above

## Installation
1. The PGS relies heavily on the .NET ecosystem. If you do not already have it installed, you must install it. Head to https://dotnet.microsoft.com/download  and download the .NET 5.0 SDK. Do not download the runtime, or the .NET Core or .NET Framework versions.
2. Next thing we need is Python.NET. First thing you'll want to do, is [download pythonnet from github](https://github.com/pythonnet/pythonnet/archive/refs/heads/master.zip) (direct download link provided). Extract the folder, and navigate into it, and keep navigating until there are no more "pythonnet-master" folders left. Now: Click `file -> open in windows powershell`. Type `pip install .` to install pythonnet.
3. Now, head [here](https://github.com/ohtrobinson/PGS/releases/latest) to download the latest version of the PGS and its files. (Make sure you download the zip file that starts with `PGS`, not the source code!) Extract it to the same folder that your project is located. The ZIP file has an inner folder, so you don't need to worry about creating a folder for the PGS.
4. Navigate into the folder, and find the `lib/` folder, and navigate into that folder. Find the following files: `PGS.dll`, `MonoGame.Framework.dll`, `FontStashSharp.MonoGame.dll`. For each of these files, right click the file, click "Properties', then find the "Unblock" checkbox, usually found at the bottom of the properties dialog. Click it, then click OK. If you do not do this, you will get an error.
5. Lastly, to check your install is working, head [here](https://github.com/ohtrobinson/PGS/blob/master/Examples/Tutorials/1-BasicWindow.py) and download the `BasicWindow.py` program (click the "view raw" button, right click the file, and click save as. Make sure it goes into the same folder to which your PGS folder is located!!). Open the file, and replace where the first line of code (that's not a comment) that says "src" with your PGS folder name. Run the file. If all goes well, a sky-blue coloured window will open!
6. If you see this window, the PGS has been installed, and you can start creating! If you're just starting out, have a look at our [tutorial series!](https://github.com/ohtrobinson/PGS/wiki/Tutorial-1:-Creating-your-first-program)

## It didn't work?
If it didn't work, try following the steps again. Do you have the correct version of .NET installed? Did Python.NET install correctly? Did you unblock the necessary PGS files?

One more thing to note, and I cannot stress this enough: **MAKE SURE THE PGS FOLDER IS IN THE SAME FOLDER AS YOUR PYTHON FILE!!!** Make sure that the PGS folder does not contain any subfolders, except for the `lib` folder. I explain the recommended file structure in the [first tutorial.](https://github.com/ohtrobinson/PGS/wiki/Tutorial-1:-Creating-your-first-program)

## I did all that, but it still didn't work/I have unexpected errors?
Rats. There may be an issue with the PGS or this tutorial. Create an issue, and I'll be sure to fix it asap.