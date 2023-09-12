## Table of contents

- [Introduction](#introduction)
- [Percentage indicator](#percentage-indicator)
- [Loading bar](#loading-bar)
- [Full progress bar](#full-progress-bar)
- [Multi progress bars](#multi-progress-bars)
- [Progress spinner](#progress-spinner)
- [Output redirection](#output-redirection)
## Introduction

From release [2.0.0](https://github.com/JustWhit3/osmanip/releases/tag/v2.0.0) of the library, also progress bars have been introduced.

Can be accessed by including:

```c++
#include <osmanip/progressbar/progressbar.hpp>
```

A list of all the customizable [settings](https://github.com/JustWhit3/osmanip/blob/main/doc/Code%20structure.md#:~:text=void%20setMax(%20bar_type,std%3A%3Astring%20time_flag%20)) of these progress bars:

- [**Type**](https://justwhit3.github.io/osmanip/classosm_1_1ProgressBar.html): percentage indicator, loading bar, full progress bar and progress spinner.
- [**Min**](https://justwhit3.github.io/osmanip/classosm_1_1ProgressBar.html): and [**max**](https://justwhit3.github.io/osmanip/classosm_1_1ProgressBar.html): values (for the loop iteration).
- [**Style**](https://justwhit3.github.io/osmanip/classosm_1_1ProgressBar.html): (ex: % or /100 for a percentage indicator, etc...). You can also create and add new ones.
- [**Messages**](https://justwhit3.github.io/osmanip/classosm_1_1ProgressBar.html).
- [**Brackets style**](https://justwhit3.github.io/osmanip/classosm_1_1ProgressBar.html) (for the loading and full progress bar).
- [**Color**](https://justwhit3.github.io/osmanip/classosm_1_1ProgressBar.html).
- [**Remaining time flag**](https://justwhit3.github.io/osmanip/classosm_1_1ProgressBar.html).
- [**CPU time-consuming info**](https://justwhit3.github.io/osmanip/classosm_1_1ProgressBar.html).
- [**Run progress bars simultaneously**](https://justwhit3.github.io/osmanip/classosm_1_1ProgressBar.html).

Here you can find some examples about how to use them into your code.

> If you want to know more precisely all the available methods of this class, visit the [code structure](https://justwhit3.github.io/osmanip/classosm_1_1ProgressBar.html) page.

## Percentage indicator

Initialize and use a percentage indicator:

```c++
osm::ProgressBar <int> percentage_bar;
percentage_bar.setMin( 5 );
percentage_bar.setMax ( 46 );
percentage_bar.setStyle( "indicator", "%" );

std::cout << "This is a normal percentage bar: " << "\n";
 for ( int i = percentage_bar.getMin(); i < percentage_bar.getMax(); i++ )
  {
   percentage_bar.update( i );
   //Do some operations...
  }
```

> **NOTE**: you can insert each `min` and `max` value you prefer, like also -3 and 52 for example, and the bar will work perfectly too.

<img src="https://github.com/JustWhit3/osmanip/blob/main/img/normal_percentage.gif" width="400">

Add a message to a percentage bar and change its style:

```c++
percentage_bar.setMessage( " processing..." );
percentage_bar.setStyle( "indicator", "/100" );
```

<img src="https://github.com/JustWhit3/osmanip/blob/main/img/message_percentage.gif" width="550">

Add CPU time consuming info when using a progress bar in loops:

```c++
std::cout << "This is a percentage bar with time consuming info: " << "\n";

for ( int i = percentage_bar.getMin(); i < percentage_bar.getMax(); i++ )
 {
  percentage_bar.setBegin();
  percentage_bar.update( i );
  //Do some operations...
  percentage_bar.setEnd();
 }

std::cout << "\n" << "Time needed to complete the previous cycle: " << percentage_bar.getTime() << " ms." << "\n";
```

<img src="https://github.com/JustWhit3/osmanip/blob/main/img/time_percentage.gif" width="500">

It is possible to add also colors and much more.

>**HINT**: To use a progress bar with a standard template data container:
>
>```c++
>std::vector<int> v = {/* list of integers */};
>
>osm::ProgressBar <int> percentage_bar;
>percentage_bar.setMin( 0 );
>percentage_bar.setMax ( v.size() );
>percentage_bar.setStyle( "indicator", "%" );
>
>for ( int i = percentage_bar.getMin(); i < percentage_bar.getMax(); ++i )
> {
>  percentage_bar.update( i );
>  //Do some operations...
> }
>```

## Loading bar

You can also create a classic loading bar:

```c++
osm::ProgressBar <int> loading_bar( 3, 25 );
loading_bar.setStyle( "loader", "#" );
loading_bar.setBrackets( "{", "}" );
loading_bar.setMessage( "processing..." );

std::cout << "This is a normal loading bar: " << "\n";
for ( int i = loading_bar.getMin(); i < loading_bar.getMax(); i++ )
 {
  loading_bar.update( i );
  //Do some operations...
 }
```

<img src="https://github.com/JustWhit3/osmanip/blob/main/img/normal_loading.gif" width="400">

And customize it with messages and time-consuming info, like the previous percentage.

## Full progress bar

You can create a full progress bar with this setting:

```c++
osm::ProgressBar <int> progress_bar;
progress_bar.setStyle( "complete", "%", "#" );
```

<img src="https://github.com/JustWhit3/osmanip/blob/main/img/mixed_bar.gif" width="400">

You can also add new customized styles, both for indicator and loader:

```c++
progress_bar.addStyle( "indicator", "|100" );
progress_bar.addStyle( "loader", ">" );
progress_bar.setStyle( "complete", "|100", ">" );
```

<img src="https://github.com/JustWhit3/osmanip/blob/main/img/mixed_bar_add.gif" width="550">

It is possible to add also time-remaining info for each progress bar type:

```c++
progress_bar.setRemainingTimeFlag( "on" );
```

>**NOTE**: to get more precise time values, and in particular if you plan to reuse the same progress bar in future loops, it would be better to add this line before each loop initialization.:
>```c++
>progress_bar.resetRemainingTime();
>```

<img src="https://github.com/JustWhit3/osmanip/blob/main/img/time_remaining.gif" width="700">

## Multi progress bars

To add more progress bar simultaneously using threads include:

```c++
#include <osmanip/progressbar/multi_progress_bar.hpp>
```

and then:

```c++
#include <threads>

std::cout << "These are 3 progress bars printed simultaneously: " << "\n" << "\n" << "\n";

osm::ProgressBar<int> prog_int;
prog_int.setMin( 0 );
prog_int.setMax ( 60 );
prog_int.setStyle( "complete", "%", "#" );
prog_int.setBrackets( "[", "]" );
prog_int.setMessage( "Installing..." );
prog_int.setColor( "red" );

osm::ProgressBar<int> prog_int_2( 5, 25 );
prog_int_2.setStyle( "complete", "%", "■" );
prog_int_2.setBrackets( "{", "}" );
prog_int_2.setMessage( "Processing..." );
prog_int_2.setColor( "purple" );

osm::ProgressBar<float> prog_float;
prog_float.setMin( 0.1f );
prog_float.setMax ( 5.8f );
prog_float.setStyle( "complete", "%", "#" );
prog_float.setBrackets( "[", "]" );
prog_float.setMessage( "Downloading..." );
prog_float.setColor( "yellow" );

auto bars = osm::MultiProgressBar( prog_int, prog_int_2, prog_float );

auto job1 = [ &bars, &prog_int ]() 
 {
  for( int i = prog_int.getMin(); i < prog_int.getMax(); i++ ) 
   {
    bars.for_one( 0, updater{}, i );
   }
 };

auto job2 = [ &bars, &prog_int_2 ]() 
 {
  for( int i = prog_int_2.getMin(); i < prog_int_2.getMax(); i++) 
   {
    bars.for_one( 1, updater{}, i );
   }
 };

auto job3 = [ &bars, &prog_float ]() 
 {
  for( float i = prog_float.getMin(); i < prog_float.getMax(); i += 0.1f ) 
   {
    bars.for_one( 2, updater{}, i );
   }
 };

std::thread first_job(job1);
std::thread second_job(job2);
std::thread third_job(job3);

first_job.join();
second_job.join();
third_job.join();

std::cout << "\n" << "\n" << "\n";
```

<img src="https://github.com/JustWhit3/osmanip/blob/main/img/multi_bars.gif" width="550">

## Progress spinner

To initialize a progress spinner:

```C++
osm::ProgressBar <int> spinner;
spinner.setMin( 2 );
spinner.setMax ( 33 );
spinner.setStyle( "spinner", "/-\\|" );
std::cout << "This is a progress spinner: " << "\n";

for ( int i = spinner.getMin(); i < spinner.getMax(); i++ )
 {
  spinner.update( i );
  //Do some operations...
 }

std::cout << "\n" << "\n";
```

<img src="https://github.com/JustWhit3/osmanip/blob/main/img/spinner.gif" width="550">

If you add a new stile to the spinner:

```C++
spinner.addStyle( "spinner", "|/_\\" );
spinner.setStyle( "spinner", "|/_\\" );
```

<img src="https://github.com/JustWhit3/osmanip/blob/main/img/spinner_2.gif" width="550">

## Output redirection

To perform output redirection when using progress bars:

```C++
#include <iostream>
#include <osmanip/progressbar/progress_bar.hpp>
#include <osmanip/redirection/output_redirector.hpp>
  
osm::OutputRedirector redirector( "output.txt" );

std::cout << "I am printing to the console!\n";

// Redirect output to the file
redirector.begin();

std::cout << "Now I am printing to a file!\n";

osm::ProgressBar<int> my_bar;
// ...

for( int i = my_bar.getMin(); i < my_bar.getMax(); i++ )
{
  // Flush the buffer at the start of each loop
  redirector.flush();

  my_bar.update( i );
}

// Return output to the console
redirector.end();
```