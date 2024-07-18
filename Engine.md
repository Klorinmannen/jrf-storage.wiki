## Starting and loading driver
````
use Projom\Storage\Database\Engine;

Engine::start();

Engine::loadDriver([
	'driver' => 'mysql',
	'host' => 'localhost',
	'port' => '3306',
	'dbname' => 'dbname',
	'username' => 'username',
	'password' => 'password'
]);
````
## Using the bootstrap file

````
use Projom\Storage\Bootstrap;

$driverConfig = [ ... ];
Bootstrap::start($driverConfig);
````

## Reseting the engine
````
use Projom\Storage\Database\Engine;

Engine::clear();
````