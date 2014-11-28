###Description

Contains the 'Session' class, which all session classes in the THINKer Framework _must_ extend.

###Properties

**private**

* _static_ instance
  * Singleton format of the session itself

**public**

* sessionID
  * Session Identifier
  * Don't always assume this is equal to the PHP Session ID. In the case of a REST API for example, there should be no PHP Session created.

***

####__construct()

_protected_

Constructor for the 'Session' class, which creates a Session object

**Params**

* N/A

**Notes**

The constructor does the following: 
* Starts a PHP sessions
* Sets the 'sessionID' property to the value of the PHP Session ID
* Generates a random CSRF Token

Overriding this function depends on the use case. In the case of a RESTful API, you should never call the parent constructor since it shouldn't have a PHP Session ID. Other cases may be where you need to add additional data into the session (such as a username or user ID), in which case you should call `parent::__construct()` before anything else.

***

####__clone()

_public_

Clones the object into another. **This has been disabled in the base session class, as this becomes a security risk!**

**Params**

* N/A

**Returns**

NULL. Throws an error when called.

**Notes**

This is just here for reference when you see it in the code, as this overrides the default 'magic method'. Don't enable this in an inherited class unless you absolutely need it!

***

####__destruct()

_public_

Destroys the PHP Session when the object itself is destroyed

**Params**

* N/A

**Return**

NULL

***

####__get()

_public_

Gets a value from the $_SESSION array

**Params**

* string $name Property Name

**Return**

mixed Requested property value

***

####__set()

_public_

Sets a value in $_SESSION

**Params**

* string $name Index/Name of the value
* mixed $value Value to be set

**Return**

mixed Data Value

***

####auth()

_public_

Checks for authorization to access a specific object

**Params**

* string $objType Object Type
  * 'section' and 'pageSection' are accepted by default, but you can come up with your own later. See Notes below.
* mixed[] $params Object Parameters

**Return**

True if Authorized, False if not

**Notes**

You are fully expected to override this somehow in your created sessions with your own ACL to check for authorization. The samples provided just allow open access.

***

####destroy()

_public_

Completely wipes the session and its contents

**Params**

* N/A

**Return**

* N/A

**Notes**

This differs from __destruct() as it clears $_SESSION and then calls session_destroy(). This is also only invoked when you call it; __destruct() is called automatically as the object is destroyed.

***

####singleton()

_public_ *static*

Returns the object in a singleton format

**Params**

* N/A

**Return**

Session in a Singleton format

***

####varExists()

_public_

Verifies that a certain property exists in the $_SESSION array

**Params**

* string $name Property Name

**Returns**

boolean True if exists, False if not

***

####verifyCsrfToken()

_public_

Checks if the provided CSRF Token matches that generated for this session

**Params**

* string $inputVarName Form item ID that the CSRF Token is provided from (default: 'csrfToken')

**Returns**

boolean True on Match, False on Mismatch