## Table of contents

- [Introduction](#introduction)
- [Canvases](#canvases)
- [2D graphics](#2D-graphics)

## Introduction

From release [3.0.0](https://github.com/JustWhit3/osmanip/releases/tag/v3.0.0) of the library, also terminal graphics have been introduced. For the moment, only 2D graphics is available, but probably, in the future, also 3D will be.

A list of all the customizable [settings](https://github.com/JustWhit3/osmanip/blob/main/doc/Code%20structure.md#:~:text=be%20explained%20here.-,Canvas,it%20internally%3B%20to%20make%20the%20changes%20effective%20in%20the%20console,-%2C%20you%20must%20use) of this feature:

- [**Size of the graphic canvas**](https://justwhit3.github.io/osmanip/classosm_1_1Canvas.html): to set the canvas dimensions.
- [**Enable or disable the canvas frame**](https://justwhit3.github.io/osmanip/classosm_1_1Canvas.html): to flag to frame or not the canvas.
- [**Set the canvas background**](https://justwhit3.github.io/osmanip/classosm_1_1Canvas.html): to set the canvas background color
- [**Put a character in the canvas**](https://justwhit3.github.io/osmanip/classosm_1_1Canvas.html): to put a character inside the canvas.
- [**Plot 2D objects**](https://justwhit3.github.io/osmanip/classosm_1_1Plot2DCanvas.html): to plot 2D mathematical functions.

Here you can find some examples about how to use terminal graphics in your code.
> If you want to know more precisely all the available methods of this class, visit the [code structure](https://justwhit3.github.io/osmanip/index.html) page.

## Canvases

To include canvas objects:

```c++
#include <osmanip/graphics/canvas.hpp>
```

To display an animation in a canvas:

```C++
#include <osmanip/manipulators/colsty.hpp>

osm::Canvas canvas(10,10);
canvas.setBackground( '.', osm::feat( osm::col, "bg white" ) + osm::feat( osm::col, "black" ) );
for( uint i = 0; i < 10; i++ )
 {
  canvas.clear();
  canvas.put( 0, 2, 'x' );
  canvas.put( i, 3, 'A', osm::feat( osm::col, "red" ) );
  canvas.put( 5, 0, 'B', osm::feat( osm::col, "blue" ) );
  canvas.put( 7, 8, 'Z', osm::feat( osm::col, "bg cyan" ) + osm::feat( osm::col, "black" ) + osm::feat( osm::sty, "bold" ) );
  canvas.refresh();
 }
```

<img src="https://github.com/JustWhit3/osmanip/blob/main/img/canvas_animation.gif" width="400">

To display a canvas with an ASCII frame:

```C++
#include <osmanip/manipulators/colsty.hpp>

osm::Canvas ascii_framed_canvas( 15, 10 );
ascii_framed_canvas.enableFrame( true );
ascii_framed_canvas.setFrame( osm::FrameStyle::ASCII, osm::feat( osm::col, "bg white" ) + osm::feat( osm::col, "black" ) );
ascii_framed_canvas.clear();
ascii_framed_canvas.put( 3, 4, 'H' );
ascii_framed_canvas.put( 4, 4, 'e' );
ascii_framed_canvas.put( 5, 4, 'l' );
ascii_framed_canvas.put( 6, 4, 'l' );
ascii_framed_canvas.put( 7, 4, 'o' );
ascii_framed_canvas.refresh();
```

<img src="https://github.com/JustWhit3/osmanip/blob/main/img/canvas_ascii_frame.png" width="400">

To draw a canvas with a box frame:

```C++
osm::Canvas box_framed_canvas( 20, 8 );
box_framed_canvas.enableFrame( true );
box_framed_canvas.setFrame( osm::FrameStyle::BOX );
box_framed_canvas.clear();
box_framed_canvas.put( 3, 4, 'H' );
box_framed_canvas.put( 4, 4, 'e' );
box_framed_canvas.put( 5, 4, 'l' );
box_framed_canvas.put( 6, 4, 'l' );
box_framed_canvas.put( 7, 4, 'o' );
box_framed_canvas.refresh();
```

<img src="https://github.com/JustWhit3/osmanip/blob/main/img/canvas_box_frame.png" width="400">

## 2D graphics

To include 2D graphics objects:

```c++
#include <osmanip/graphics/plot_2D.hpp>
```

To plot 2D canvas with sin and cos functions:

```C++
#include <functional>
#include <osmanip/manipulators/colsty.hpp>

std::cout << "\n" << "Plot2DCanvas with sin and cos" << "\n";
osm::Plot2DCanvas plot_2d_canvas( 50, 20 );
plot_2d_canvas.setBackground( ' ', osm::feat( osm::col, "bg white" ) );
plot_2d_canvas.enableFrame( true );
plot_2d_canvas.setFrame( osm::FrameStyle::BOX, osm::feat( osm::col, "bg white" ) + osm::feat( osm::col, "black" ) );
plot_2d_canvas.enableFrame( true );
plot_2d_canvas.setFrame( osm::FrameStyle::BOX, osm::feat( osm::col, "bg white" ) + osm::feat( osm::col, "black" ) );
plot_2d_canvas.setScale( 1/3.14, 0.2) ;
for( float i = 0; i < 40; i++ )
 {
  plot_2d_canvas.setOffset( i/3.14, -2 );
  plot_2d_canvas.clear();
  plot_2d_canvas.draw( std::function <float( float )>( []( float x ) -> 
                       float{ return std::cos( x ); } ), 'X', osm::feat( osm::col, "bg white" ) + osm::feat( osm::col, "bd red" ) );
  plot_2d_canvas.draw( std::function <float( float )>( []( float x ) -> 
                       float{ return std::sin( x ); } ), 'X', osm::feat( osm::col, "bg white" ) + osm::feat( osm::col, "bd blue" ) );
  plot_2d_canvas.refresh();
  sleep_for( milliseconds( 100 ) );
 }
```

<img src="https://github.com/JustWhit3/osmanip/blob/main/img/canvas_sincos.gif" width="400">