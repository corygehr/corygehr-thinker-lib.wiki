###Description

Contains the 'Controller' abstract class, which all controllers in the THINKer Framework _must_ extend.

###Dependencies

**Standard Libraries**

* ReflectionClass

###Properties

**protected**

* allowOpenAccess (default: false)
  * Boolean value which overrides access control and allows all users to access the controller
  * This can be overridden in the class itself, or within the '__construct()' function of the controller if you wish to specify this only for certain methods in the controller
* data
  * Array which stores the data which will be presented to the view
* reflectionClass
  * ReflectionClass object for the object, which contains information about itself

**public**

* session
  * Stores the session class in a singleton format
* view
  * String containing the name of the View to be used for the controller

***

####__construct()
Constructor for the 'Controller' class, which creates a Controller object (when extended)

**Params**

* N/A

**Notes**

The constructor does the following: 
* Creates the ReflectionClass object
* Initializes the 'data' array
* Checks if the user has overridden the default view in the URL by adding a 'view' URL parameter
  * If so, it changes the view appropriately
  * Note that the existence of the specified view is not verified until later in the page load process
* Determines the proper session class to use
  * If no session_class has been specified in the application configuration, it defaults to 'Open', which makes the page publicly available
* Loads the session into the local 'session' property
* Determines, based on the session class, if the user is authorized to load the page
  * If the user is not authorized, they could still gain access if 'allowOpenAccess' is 'true' for the controller

If you need to override this function, it is recommended that you still call `parent::__construct()` in the overridden function. You can change the necessary values prior to calling this if required.

***

####defaultSubsection()
Returns the name of the default subsection to be used if none is specified when calling this controller from the browser.

**Params**

* N/A

**Return**

string Default Subsection Name

***

####getData()
Returns the full $data array

**Params**

* N/A

**Return**

mixed[] Array of data being passed to the view

***

####getVal()
Gets a specific value from the $data array

**Params**

* string $name Index/Name of the value

**Return**

mixed Data Value

**Example**

*Get the value of the 'name' index in $data (assumes the function is being called within the controller class)*

`$myName = $this->getVal('name');`

***

####set()
Sets a value in the $data array

**Params**

* string $key Array Key
* mixed $value Value to be passed

**Return**

mixed Value passed

**Example**

*Set the 'name' value in the $data array (assumes function is being called in the context of the controller class)*

`$this->set('name', 'Carl');`

*Set the value from a query, but also keep it in a local variable (also assumes function is being called in the context of the controller class)*

`$this->name = $this->set('name', $_DB['thinker']->doQueryAns($query, $params));`
`echo $this->name; // Outputs 'Carl', assuming the query's returned value is 'Carl'`

***

####toArray()
Returns the contents of the controller object in a key->value format (ex. the $name property becomes the 'name' index in the returned array)

**Params**

* N/A

**Return**

mixed[] Object values