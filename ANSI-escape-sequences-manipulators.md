## Table of contents

- [Colors and styles manipulators](#colors-and-styles-manipulators)
  - [The `osm::feat` function](#the-osmfeat-function)
  - [The `osm::RGB` function](#the-osmrgb-function)
  - [The `osm::print` function](#the-osmprint-function)
  - [The `osm::OS_Decorator` class](#the--osm--os-decorator--class)
- [Cursor manipulators](#cursor-manipulators)
  - [Cursor navigation](#cursor-navigation)
  - [The `osm::go_to` function](#the-osmgoto-function)
  - [Terminal control sequences](#terminal-control-sequences)

## Colors and styles manipulators

Can be used to change the color / style of the output-stream of a program.

They are defined into the `col` and `sty` maps and can be accessed by including the following header and:

```c++
#include <osmanip/manipulators/colsty.hpp>
```

List of available **colors**: black. red, green, orange, blue, purple, cyan, gray, dk gray, lt red, lt green, yellow, lt blue, lt purple, lt cyan, white.

> **NOTE**: `lt` stands for "light" and `dk` stands for dark.

List of available **background colors**: `bg black, bg red, bg green, bg orange, bg cyan, bg purple, bg blue, bg gray, bg dk gray, bg lt red, bg lt green, bg yellow, bg lt blue, bg lt purple, bg ly cyan, bg white`.

List of available **bold colors**: `bd black, bd red, bd green, bd orange, bd blue, bd purple, bd cyan, bd gray`.

List of available **styles**: `bold, faint, italics, underlined, blink, inverse, invisible, crossed, d-underlined`.

List of the available **reset commands**: `all, color, bg color, bd color, bd/ft, italics, underlined, blink, inverse, invisible, crossed`.

see next section for more details.

A list of all the supported color / style features (part of the output of the [*examples/manipulators.cpp*](https://github.com/JustWhit3/osmanip/blob/main/examples/manipulators.cpp) program) is the following:

<img src="https://github.com/JustWhit3/osmanip/blob/main/img/output.png">

Blink string feature:

<img src="https://github.com/JustWhit3/osmanip/blob/main/img/blink.gif" width="250">

### The `osm::feat` function

Can be accessed with:

```c++
#include <osmanip/manipulators/colsty.hpp>
```

To change the color of the output stream of a program:

```c++
std::cout << osm::feat( osm::col, "red" ) << "This stream is red!" << osm::feat( osm::rst, "color" );
```

This will color the output stream in red until the `osm::feat( osm::rst, "color" )` function is met again, in order to reset the output stream color.

You can also print mixed color and style strings:

```c++
std::cout << osm::feat( osm::sty, "underlined" ) << osm::feat( osm::col, "red" ) << "This is an underlined red string." << osm::feat( osm::rst, "all" );
```

This will underline and color the output stream in red until the `osm::feat( osm::rst, "all" )` function is met again, in order to reset all the output stream color / style.

### The `osm::RGB` function

Can be accessed with:

```c++
#include <osmanip/manipulators/colsty.hpp>
```

It is possible to access a wider variety of colors by directly using the `osm::RGB(int r, int g, int b)` function and the corresponding rgb color codes from [this page](http://www.aksiom.net/rgb.html). For example:

```c++
std::string DeepPink = osm::RGB( 255, 20, 147 );
std::cout << DeepPink << "This stream is deep pink!" << osm::feat( osm::rst, "color" );
```

### The `osm::print` function

Can be accessed with:

```c++
#include <osmanip/manipulators/printer.hpp>
```

The [`osm::print`](https://github.com/JustWhit3/osmanip/blob/main/include/manipulators/printer.hpp#:~:text=template%20%3Ctypename,bold%22%20) function is used to print one or more strings (or other type of objects) in the output stream, specifying also the stream you want to write into. It is inspired by the Python `print` function.

```c++
#include <osmanip/manipulators/printer.hpp>
osm::print( std::cout, "This is the ", "\"print\" ", "function for the normal output stream! ", 100, "% working!" );
```

### The `osm::OS_Decorator` class

Can be accessed with:

```c++
#include <osmanip/manipulators/printer.hpp>
```

This class is used to set the style of a given stream. It can be used at the beginning of a program and changes will remain static until the destructor is met or a [reset](https://justwhit3.github.io/osmanip/classosm_1_1OS__Decorator.html#:~:text=style%20of%20a%20stream.%20More...-,void%C2%A0,resetStyle%20(const%20std%3A%3Astring%20%26style_type%2C%20std%3A%3Aostream%20%26os%3Dstd%3A%3Acout),-Method%20used%20to%20reset%20the) function is called. Full documentation is [here](https://justwhit3.github.io/osmanip/classosm_1_1OS__Decorator.html).

Example usage:

```c++
osm::OS_Decorator my_shell;

// Change std::cout predefined style
my_shell.setColor( "green", std::cout );
my_shell.setStyle( "underlined", std::cout );

my_shell( std::cout ) << "The stdout stream has been changed using the OS_Decorator class!" << "\n";

// Change std::cerr predefined style
my_shell.setColor( "red", std::cerr );
my_shell.setStyle( "bold", std::cerr );

my_shell( std::cerr ) << "The stderr stream has been changed using the OS_Decorator class!" << "\n";
```

Changes can be reset when you want:

```c++
// doing something...
my_shell.resetColor( "color", std::cout )
```

It is possible to add more than one styles together:

```c++
my_shell.setStyle( "bold underlined", std::cout )
```

To remove only one of the styles:

```c++
my_shell.removeStyle( "underlined", std::cout )
```

## Cursor manipulators

Can be used to manipulate the cursor position in the terminal

### Cursor navigation

Can be accessed with:

```c++
#include <osmanip/manipulators/cursor.hpp>
```

You can modify the cursor navigation in all the 4 directions (up, down, right, left) by using the `osm::feat` function [overload](https://justwhit3.github.io/osmanip/namespaceosm.html#a89eb04b3457ccd8ddf2d0baf76840961) within the `osm::crs` map and add a third argument to the function itself, in order to increase the parameter of the ANSI code of the cursor navigation (see [*manipulators/cursor.cpp*](https://justwhit3.github.io/osmanip/namespaceosm.html#abcc750efa890afcbe8495f276e029ee0:~:text=%E2%97%86-,feat()%20%5B2/2%5D,-std%3A%3Astring%20osm), for example:

```c++
std::cout << osm::feat( osm::crs, "left", "10" ) << "Moving cursor on the left by 10 units";
```

It is not so easy to show a simple example of this feature. Certainly, a very intuitive application is for progress bars creation, explained in the next section. See the progress bar update method definition in [*progressbar/progress_bar.cpp*](https://github.com/JustWhit3/osmanip/blob/main/src/progressbar/progress_bar.cpp#:~:text=output_%20%3D%20feat(%20crs,getStyle()%3B)) for more information.

### The `osm::go_to` function

Can be accessed with:

```c++
#include <osmanip/manipulators/cursor.hpp>
```

The [`osm::go_to`](https://justwhit3.github.io/osmanip/namespaceosm.html#ad0ec07fe2d7e4b3f5780598f654170fd) functions is used to put the cursor in a precise (x,y) point of the terminal.

To move the cursor into (3,4):

```c++
std::cout << osm::go_to( 3, 4 );
```

### Terminal control sequences

Can be accessed with:

```c++
#include <osmanip/manipulators/cursor.hpp>
```

You can add a terminal control sequency to your output by using the `osm::feat` function within the `osm::tcs` or `osm::tcsc` maps.

For example, to output a bell sound from your computer:

```c++
std::cout << osm::feat( osm::tcs, "bell" );
```

List of the available terminal control sequences:

- `bell` (bell sound)
- `bksp` (backspace)
- `tab`
- `lfd` (line feed)
- `ffd` (form feed)
- `crt` (carriage return)
- `hcrs` (hide cursor)
- `scrs` (show cursor)

List of the available terminal control sequences for clear screen / line:

- `csc` (clear screen)
- `cln` (clear line)
