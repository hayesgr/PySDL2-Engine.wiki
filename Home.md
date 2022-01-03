# Welcome to the PySDL2-Engine wiki!

PySDL2-Engine is not affiliated with pysdl2 library other than we simply make use of it.
* So if you have questions regarding this engine don't bother them.
* If you have question regarding pysdl2 they should be directed to them.
* Python 3.10.1 or above is required

PySDL2-Engine is Object Orientated and state based.
This game engine is a port of my own C++ engine.

There is a primary class called Game it is found in the file [Game Engine.py](https://github.com/hayesgr/PySDL2-Engine/blob/main/Game%20Engine.py)
There are a number of functions that belong to the Game class that reside out side that file.
* load_content() is located in [_load_content.py](https://github.com/hayesgr/PySDL2-Engine/blob/main/_load_content.py)
* event_handler() is located in [_eventhandler.py](https://github.com/hayesgr/PySDL2-Engine/blob/main/_eventhandler.py)
* update() is located in [_update.py](https://github.com/hayesgr/PySDL2-Engine/blob/main/_update.py)
* render() is located in [_render.py](https://github.com/hayesgr/PySDL2-Engine/blob/main/_render.py)
* cleanup() is located in [_cleanup.py](https://github.com/hayesgr/PySDL2-Engine/blob/main/_cleanup.py)

By state based I mean the primary game class stores a state value. That is used to determine what code is ran.
We are making use of pythons match case so python 3.10.1 or above is required to make use of this engine.

I've also included a Keyboard handler, mouse handler, timer class, and asset manager.

## Event Handler
The event handler is primarily a state based system. The primary functionality is broken into two parts.
The first is events that happen to the program regardless of what the state is or what screen you are in.
Those types of events are handled in the _eventhandler.py file.

The second is events that effect just a single screen or game play and so on. Those events should be handled through the keyboard handler or mouse handler. Those make it possible to use the event system outside of the event handler so that code can be kept clean and in areas it is associated with.

If you were to build a menu system you could approach this in two ways build its own separate event handler that works with the games event handler utilizing user / custom event handles ([SDL_UserEvent](https://wiki.libsdl.org/SDL_UserEvent)) or one could use the mouse and keyboard handler.
Either way the code should reside outside the eventhandler.py.

Game keyboard and mouse movement and clicks are best handled via their handlers.

## Asset Manager

I included the asset manager for a number of reasons. It saves in work, reduced memory leaks, and makes for cleaner projects.
It also has good performance.
* When you load an image you are given the opportunity to give it an easy to remember name. Do not use the same name more than once.
If you do it will write over the previous asset and create memory leaks.
* The asset manager uses a library to store location information and an array to store all the assets.
Each asset on loading is stored in a class that has its own cleanup method to reduce the code work and keeping track of cleaning up.
When you load an asset it returns the index value of the asset position in the array.
This gives you two ways to use the asset you can directly access the index or access it by name.
* For sound and music play functions have also been built in.
* You also have a way of removing assets so if you want to free up memory and load other assets that is possible.
* The asset manager handles the memory cleanup for the assets loaded into it.



