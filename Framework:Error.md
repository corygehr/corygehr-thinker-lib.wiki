###Description

Contains the 'Error' class, which contains the error handler function for the THINKer Framework.

***

####errorHandler()

_public_ **static**

Error handling function

**Params**

_The following are all passed by PHP. See [set_error_handler()'s documentation](http://php.net/manual/en/function.set-error-handler.php) on the PHP website for more on each of these._

* int $errNo Error Level
* string $errMsg Error Message
* string $errFile File where the Error occurred
* int $errLine Line Number within File where Error occurred
* mixed[] $errContext Error Context Array

**Notes**

You'll almost never have to call this function explicitly. This is set in the framework globals file and more serves to help you when debugging.