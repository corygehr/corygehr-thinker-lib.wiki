###Description

Contains functions for interacting with data submitted to a controller.

***

####cookie()
Retrieves data passed via a cookie ($_COOKIE[])

**Params**

* string $name Variable Name
* boolean $required Required Variable (default: false)

**Return**

string Variable Value OR NULL on failure

**Example**

*Get the non-required value from the 'sid' cookie*

`Request::cookie('sid');`

*Get the required value from the 'sid' cookie*

`Request::cookie('sid', true);`

**Notes**

If $required is set to true and the value does not exist, an error will be triggered in PHP (E_USER_ERROR -- default value for trigger_error()).

***

####get()
Retrieves data passed using the 'get' method ($_GET[]), typically from a URL

**Params**

* string $name Variable Name
* boolean $required Required Variable (default: false)

**Return**

string Variable Value OR NULL on failure

**Example**

*Get the non-required value 'username'*

`Request::get('username');`

*Get the required value 'username'*

`Request::get('username', true);`

**Notes**

If $required is set to true and the value does not exist, an error will be triggered in PHP (E_USER_ERROR -- default value for trigger_error()).

***

####post()
Retrieves data passed using the 'post' method ($_POST[])

**Params**

* string $name Variable Name
* boolean $required Required Variable (default: false)

**Return**

string Variable Value OR NULL on failure

**Example**

*Get the non-required value 'username'*

`Request::post('username');`

*Get the required value 'username'*

`Request::post('username', true);`

**Notes**

If $required is set to true and the value does not exist, an error will be triggered in PHP (E_USER_ERROR -- default value for trigger_error()).

***

####request()
Retrieves data passed from any method ($_REQUEST[]), which includes values from $_COOKIE, $_GET, and $_POST

**Params**

* string $name Variable Name
* boolean $required Required Variable (default: false)

**Return**

string Variable Value OR NULL on failure

**Example**

*Get the non-required value 'username'*

`Request::request('username');`

*Get the required value 'username'*

`Request::request('username', true);`

**Notes**

If $required is set to true and the value does not exist, an error will be triggered in PHP (E_USER_ERROR -- default value for trigger_error()).

Generally you should know where your data is coming from, so using this isn't recommended for most cases.

***