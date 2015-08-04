### General
* While the library has been used for products internally, it was never widgetized in a way where integrating it was fast and simple.
* An iOS cocopod is being worked on, but Android support is currently orphaned.
* There are no sensible defaults for properties like color, font, size, etc. So, if you do not specify these properties, you will not see anything. (it would be nice to have builtin and configurable themes that provide these defaults.)
* Layout requires specification of the expected maximum width of text labels.
* More series types (candlestick, bar, etc)


### Android
The sandbox project is using a build system from pre 1.3 android-tools, where C++ support on gradle was limited. A port to the new build system allowing debug, static analysis, and code suggestions would be appreciated.


### iOS