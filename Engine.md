## How to use 

The purpose of the engine is to load in drivers and keep track of them.<br>
It offers an interface through the dispatch method to the in-use driver, issuing actions to the driver.

### Starting the engine

Boots the engine into a default mode
````
use Projom\Storage\Database\Engine;

Engine::start();
````

### Clearing the engine

Resets the engine entirely as if the engine was never started.
````
use Projom\Storage\Database\Engine;

Engine::clear();
````

### Loading a driver

Load your driver using an array as your credentials configuration.<br>
Information such as dsn, username and password.

This method can be called multiple times to load more than one driver.<br>
The last driver loaded will be the one in-use as default.
````
use Projom\Storage\Database\Engine;

// Load the configuration as you preferr.
$config = [ 'username' => '...', 'password' => '...', ... ];

Engine::loadDriver($config);
````

### Change driver in-use

If your engine have multiple drivers loaded you can swap between them easily.<br>
If the driver requested is not loaded by the engine an exception will be raised.
````
use Projom\Storage\Database\Engine;
use Projom\Storage\Database\Engine\Driver;

// Load multiple drivers
Engine::loadDriver($config_1);
Engine::loadDriver($config_2);

// Driver config_2 is in-use as its the last one loaded.

// Change driver and run queries.
Engine::useDriver(Driver::DriverName1);
DB::query($collection)->select($fields);

// Change driver and run more queries.
Engine::useDriver(Driver::DriverName2);
DB::query($collection)->select($fields);
````
