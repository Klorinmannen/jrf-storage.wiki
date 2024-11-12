## How to use 
The purpose of the engine is to load in drivers and keep track of them.<br>
It offers an interface through the dispatch method to the in-use driver, issuing actions to the driver.

### Starting the engine
Boots the engine into a default mode
````
use Projom\Storage\Engine;

Engine::start();
````

### Clearing the engine
Resets the engine entirely as if the engine was never started.
````
use Projom\Storage\Engine;

Engine::clear();
````

### Loading a driver
Load your driver using an array with your configuration.<br>
Information such as dsn, username and password.

This method can be called multiple times to load more than one driver.<br>
The last driver loaded will be the one in-use as default.
````
use Projom\Storage\Engine;

// Load the configuration.
$config = [ 'driver'=> 'mysql','connection' => [[..., ..., ...],  ...] ];

Engine::loadDriver($config);
````

### Change driver in-use
If your engine have multiple drivers loaded you can swap between them easily.<br>
If the driver requested is not loaded by the engine an exception will be raised.
````
use Projom\Storage\Engine;
use Projom\Storage\Engine\Driver\Driver;
use Projom\Storage\Query\MySQLQuery;

// Load multiple drivers.
// Driver config_2 is in-use as its the last one loaded.
Engine::loadDriver($config_1);
Engine::loadDriver($config_2);

// Change driver.
Engine::useDriver(Driver::DriverName1);
Engine::useDriver(Driver::DriverName2);
````
