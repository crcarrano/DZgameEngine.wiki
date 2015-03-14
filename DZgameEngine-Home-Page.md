DZgameEngine is a modular game engine that can be used for both 2D and 3D games.

The engine is completely object oriented, it is written in C++, and it is platform independent. To achieve this last goal, DZgameEngine uses the SDL library v.2 and in the future it will have full OpenGL support.

Games can be built by providing a list of objects that represent all the possible items used by the game: backgrounds, moveable physical objects, characters, tiles, and so forth.

Each object provides methods to update their status and position in the game, and to draw themselves on the screen. Drawing, in particular, can be achieved with different technologies, which can be plugged in the object classes by the mean of wrappers to the actual graphical interface. Currently, a wrapper is provided for SDLv2 and, in the future, support for OpenGL will also be provided.

The engine also supports a state machine. States can be used to represent specific scenarios of the game or game levels. Support is currently provided also to access external I/O resources, like keyboard, mouse and joystick. Sound is not currently supported, but it is in the 'to do' list.

All the game-specific objects and rules are described in a XML configuration file, which is read by the engine during initialization. Based on that information, the engine takes care of instantiating the appropriate objects and coordinate their activities to properly run the game. The game developer only needs to take care of defining the various objects that are part of the game, the way they interact with other objects, and the rules of the game.

In order to achieve the best performance, the game engine tries to avoid as much a possible the use of C++ libraries. Instead, the engine provides its own classes for data manipulation and other necessities, that are designed for speed and not for generalized usage.

Main development is done under Linux, but given the cross platform portability of SDL and OpenGL, it should be possible to reuse the engine code, as is, on other platforms like Windows, OSX, and Android.

The engine is licensed under GPL-2.0.

(See also http://www.dazzlingsolutions.com/ for further information)