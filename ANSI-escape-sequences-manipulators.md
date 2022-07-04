## Table of contents

- [Options](#options)
  - [Enabling ANSI escape sequences (Windows)](#enabling-ansi-escape-sequences-windows)
  - [Enabling UNICODE characters (Windows)](#enabling-unicode-characters-windows)
  - [Hide cursor](hide-cursor)
- [Output stream manipulators](#output-stream-manipulators)
  - [Colors and styles manipulation](#colors-and-styles-manipulation)
  - [Cursor navigation](#cursor-navigation)
  - [Terminal control sequences](#terminal-control-sequences)
  - [Extra functions (print and others)](#extra-functions-print-and-others)
  - [osm::OS_Decorator class](OS-decorator-class)

## Options

To set specific options you can use the [`osm::OPTION`](https://justwhit3.github.io/osmanip/namespaceosm.html#ab97e4347ae4e25d091a0b79b118e2a29:~:text=%E2%97%86-,OPTION(),-template%3Ctypename%20T) function, within the corresponding `enum`.

### Enabling ANSI escape sequences (Windows)

In some Windows operating systems you may need to manually enable ANSI escape sequences, in order to correctly use all the features of the library. To do this you can use the [osm::enableANSI](https://justwhit3.github.io/osmanip/namespaceosm.html#a0f45bbea2f7a0b9c6229c797dc4f7c59) function at the beginning of the program and the [osm::disableANSI](https://justwhit3.github.io/osmanip/namespaceosm.html#af472191a970f5e5f16b3eb1f8dbe95db) one at the end, to come back to the previous settings. An easy way is to call them withing the `OPTION` function:

```c++
osm::OPTION( osm::ANSI::ON );
// doing some stuff...
osm::OPTION( osm::ANSI::ON );
```

### Enabling UNICODE characters (Windows)

What is written in previous paragraph holds also for UNICODE characters (used in the [plot_2D](https://github.com/JustWhit3/osmanip/blob/main/include/graphics/plot_2D.hpp) module for example). They can be enable in this way:

```c++
osm::OPTION( osm::UNICODECH::ON );
// doing some stuff...
osm::OPTION( osm::UNICODECH::ON );
```

### Hide cursor

To hide the cursor in a certain program and then re-enabling it:

```c++
osm::OPTION( osm::CURSOR::OFF );
// doing some stuff...
osm::OPTION( osm::CURSOR::ON );
```


> It may happens that cursor disappears if stopping a program in which a progress bar is running. In this case you have to simply close the terminal and open a new one to restore it.

## Output stream manipulators

### Colors and styles manipulation

Can be accessed with:

```c++
#include <osmanip/manipulators/colsty.hpp>
```

List of the supported color / style features (part of the output of the [*examples/manipulators.cpp*](https://github.com/JustWhit3/osmanip/blob/main/examples/manipulators.cpp) program):

<img src="https://github.com/JustWhit3/osmanip/blob/main/img/output.png">

Blink string feature:

<img src="https://github.com/JustWhit3/osmanip/blob/main/img/blink.gif" width="250">

If you want to change for example the output stream color into red you have to call the `feat` function and give it the `col` map as a first argument and the color name as the second one. See the following example:
```c++
std::cout << osm::feat( osm::col, "red" ) << "This stream is red!" << osm::reset( "color" );
```
This will color the output stream in red until the `osm::reset( "color" )` function is met again, in order to reset the output stream color.

It is possible to access a wider variety of colors by directly using the `osm::RGB( int r, int g, int b )` function and the corresponding rgb color codes from [this page](http://www.aksiom.net/rgb.html). For example:
```c++
std::string DeepPink = osm::RGB( 255, 20, 147 );

std::cout << DeepPink << "This stream is deep pink!" << osm::reset( "color" );
```

You can also print mixed color and style strings:
```c++
std::cout << osm::feat( osm::sty, "underlined" ) << osm::feat( osm::col, "red" ) << "This is an underlined red string." << osm::reset( "all" );
```
This will underline and color the output stream in red until the `osm::reset( "all" )` function is met again, in order to reset all the output stream color / style.

List of available colors [here](https://github.com/JustWhit3/osmanip/blob/main/src/manipulators/colsty.cpp#:~:text=const%20std%3A%3Amap%20%3Cstd%3A%3Astring%2C%20std%3A%3Astring%3E%20col).
List of available styles [here](https://github.com/JustWhit3/osmanip/blob/main/src/manipulators/colsty.cpp#:~:text=const%20std%3A%3Amap%20%3Cstd%3A%3Astring%2C%20std%3A%3Astring%3E%20sty).
List of the reset commands [here](https://github.com/JustWhit3/osmanip/blob/main/src/manipulators/colsty.cpp#:~:text=const%20std%3A%3Amap%20%3Cstd%3A%3Astring%2C%20std%3A%3Astring%3E%20rst).

### Cursor navigation

Can be accessed with:

```c++
#include <osmanip/manipulators/cursor.hpp>
```

You can modify the cursor navigation in all the 4 directions (up, down, right, left) by using the `osm::feat` function overload within the `osm::crs` map and add a third argument to the function itself, in order to increase the parameter of the ANSI code of the cursor navigation (see [*manipulators/cursor.cpp*](https://justwhit3.github.io/osmanip/namespaceosm.html#abcc750efa890afcbe8495f276e029ee0:~:text=%E2%97%86-,feat()%20%5B2/2%5D,-std%3A%3Astring%20osm), for example:

```c++
std::cout << osm::feat( osm::crs, "left", "10" ) << "Moving cursor on the left";
```

> If you want to know all the available features, visit the [code structure](https://justwhit3.github.io/osmanip/cursor_8cpp.html) page.

It is not so easy to show a simple example of this feature. Certainly, a very intuitive application is for progress bars creation, explained in the next section. See the progress bar update method definition in [*progressbar/progress_bar.cpp*](https://github.com/JustWhit3/osmanip/blob/main/src/progressbar/progress_bar.cpp#:~:text=output_%20%3D%20feat(%20crs,getStyle()%3B)) for more information.

### Terminal control sequences

Can be accessed with:

```c++
#include <osmanip/manipulators/cursor.hpp>
```

You can add a terminal control sequency to your output by using the `osm::feat` function within the `osm::tcs` or `osm::tcsc` maps (depends on the task), in this way:
```c++
std::cout << osm::feat( osm::tcs, "bell" );
```
For example, the previous command will output a bell sound from your computer.
> If you want to know all the available features, visit the [code structure](https://justwhit3.github.io/osmanip/cursor_8cpp.html) page.

If you plan to use the sequences for clearing screen / line, please have a look [here](https://justwhit3.github.io/osmanip/namespaceosm.html#ac7e18d52b63a1c96c42a1a0bb009d369) to fully understand their usage.

## Extra functions (print and others)

Some extra functions are provided:
- [`osm::go_to`](https://justwhit3.github.io/osmanip/namespaceosm.html#ad0ec07fe2d7e4b3f5780598f654170fd): to put the cursor in a precise (x,y) point of the terminal.

```c++
#include <osmanip/manipulators/cursor.hpp>
osm::go_to( 3, 4 ); // Move to coordinate (3,4) the cursor.
```

- [`osm::print`](https://github.com/JustWhit3/osmanip/blob/main/include/manipulators/printer.hpp#:~:text=template%20%3Ctypename,bold%22%20): it is used to print one or more strings (or other type of objects) in the output stream, specifying also the stream you want to write to. It is inspired by the Python `print` function.

```c++
#include <osmanip/manipulators/printer.hpp>
osm::print( std::cout, "This is the ", "\"print\" ", "function for the normal output stream! ", 100, "% working!" );
```

## osm::OS_Decorator class

This class is used to set the style of a given stream. It can be used at the beginning of a program and changes will remain static until the destructor is met or a [reset](https://justwhit3.github.io/osmanip/classosm_1_1OS__Decorator.html#:~:text=style%20of%20a%20stream.%20More...-,void%C2%A0,resetStyle%20(const%20std%3A%3Astring%20%26style_type%2C%20std%3A%3Aostream%20%26os%3Dstd%3A%3Acout),-Method%20used%20to%20reset%20the) function is called. Full documentation is [here](https://justwhit3.github.io/osmanip/classosm_1_1OS__Decorator.html).

Can be accessed by including:

```c++
#include <osmanip/manipulators/printer.hpp>
using namespace osm //to improve examples readability (avoid if possible).
```

Example usage:

```c++
OS_Decorator my_shell;

// Change std::cout predefined style
my_shell.setColor( "green", std::cout );
my_shell.setStyle( "underlined", std::cout );

std::cout << "The stdout stream has been changed using the OS_Decorator class!" << "\n";

// Change std::cerr predefined style
my_shell.setColor( "red", std::cerr );
my_shell.setStyle( "bold", std::cerr );

std::cerr << "The stderr stream has been changed using the OS_Decorator class!" << "\n";
```

Changes can be reset when you want:

```c++
// doing something...
my_shell.resetColor( "color", std::cout )
```