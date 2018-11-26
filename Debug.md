# How to Debug Sections of Code
## App::debug($test_param, [optional] true);

### Function to test data at specific code points
#### @param Mixed $test Data for testing
#### @param Boolean $die End code execution

if App::debug is set to true, Code execution stops otherwise it continues.
App::debug can be used in controllers, models or views for testing code functionality
