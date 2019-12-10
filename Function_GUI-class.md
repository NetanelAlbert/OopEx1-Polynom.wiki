Function_GUI class extends ArrayList.

GUI - Graphical User Interface - Full definition of GUI - [Wikipedia page]( https://en.wikipedia.org/wiki/Graphical_user_interface.)

Function_GUI class have some functions:

1.initFromFile - Init a new collection of functions from a file (each function in a row use toString()).
 
2.saveToFileB -  Save all the functions in the collection  to given file (each function in a row use initFromString).

3.drawFunctions - gets (int width, int height, Range rx, Range ry, int resolution), function that draws all the functions in the collection in a GUI window using the given parameters for the GUI window and the range & resolution.

4.drawFunctions - gets String 'json_file', function that draws all the functions in the collection in a GUI window using the given JSON file.(used Gson library. definition of Gson - [Wikipedia page]( https://en.wikipedia.org/wiki/Graphical_user_interface.).

We also have Unit test for function GUI class.

![2019-12-10 (2)](https://user-images.githubusercontent.com/57085913/70539683-b9739880-1b6c-11ea-8943-70766740bc49.png)