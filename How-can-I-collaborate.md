### General
While the library has been used for products internally, it was never widgetized in a way where integrating it was fast and simple. It is also missing several key chart types that other platform-specific libraries already support.

* There are no sensible defaults for properties like color, font, size, etc. So, if you do not specify these properties, you will not see anything. (it would be nice to have builtin and configurable themes that provide these defaults.)
* Layout requires specification of the expected maximum width of text labels.
* More series types (candlestick, bar, etc)


### Android
* The sandbox project is using a build system from pre 1.3 android-tools, where C++ support on gradle was limited. A port to the new build system allowing debug, static analysis, and code suggestions would be appreciated.

* Creation of a AAR library wrapping for general cases, that could be later uploaded to the nexus for binary distribution.


### iOS
* A cocopod is currently being worked on, but any external help would be appreciated.