## Table of contents

- [Introduction](#introduction)
- [Enabling ANSI escape sequences (Windows)](#enabling-ansi-escape-sequences-windows)
- [Enabling UNICODE characters (Windows)](#enabling-unicode-characters-windows)
- [Hide cursor](hide-cursor)

## Introduction

To set specific options you can use the [`osm::OPTION`](https://justwhit3.github.io/osmanip/namespaceosm.html#ab97e4347ae4e25d091a0b79b118e2a29:~:text=%E2%97%86-,OPTION(),-template%3Ctypename%20T) function, within the corresponding `enum class` object.

## Enabling ANSI escape sequences (Windows)

In some Windows operating systems you may need to manually enable ANSI escape sequences, in order to correctly use all the features of the library. To do this you can use the [`osm::enableANSI`](https://justwhit3.github.io/osmanip/namespaceosm.html#a0f45bbea2f7a0b9c6229c797dc4f7c59) function at the beginning of the program and the [`osm::disableANSI`](https://justwhit3.github.io/osmanip/namespaceosm.html#af472191a970f5e5f16b3eb1f8dbe95db) one at the end, to come back to the previous settings. An easy way is to call them withing the `OPTION` function:

```c++
osm::OPTION( osm::ANSI::ON );
// doing some stuff...
osm::OPTION( osm::ANSI::ON );
```

## Enabling UNICODE characters (Windows)

What is written in previous paragraph holds also for UNICODE characters (used in the [plot_2D.hpp](https://github.com/JustWhit3/osmanip/blob/main/include/graphics/plot_2D.hpp) module for example). They can be enable in this way:

```c++
osm::OPTION( osm::UNICODECH::ON );
// doing some stuff...
osm::OPTION( osm::UNICODECH::ON );
```

## Hide cursor

To hide the cursor in a certain program and then re-enabling it:

```c++
osm::OPTION( osm::CURSOR::OFF );
// doing some stuff...
osm::OPTION( osm::CURSOR::ON );
```

> It may happens that cursor disappears if stopping a program in which a progress bar is running. In this case you have to simply close the terminal and open a new one to restore it.
