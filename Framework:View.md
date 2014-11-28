###Description

Contains the 'View' class, which handles view generation.

***

####factory()

_public_ *static*

Draws the presentation layer for a section

**Params**

* string $view View Class
* Controller $section Controller with the data to be presented

**Notes**

Uses the factory design pattern to select the correct view and then calls upon its 'display' method. If the specified view doesn't exist, an error is thrown.