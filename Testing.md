Tests are executed through Travis CI every time a commit is made to the 'development' or 'master' branches. You can view their statuses on the home page for this repository.

Tests **must** be created for every class included in this library to ensure its functionality remains consistent over time. Additionally, they should be updated each time an existing class changes to ensure all cases are being covered.

All test classes are located in the *tests* directory. Each test class should follow the format _Test{Class}_. For example, tests for the Request class would be called 'TestRequest' and be located in tests/TestRequest.php.