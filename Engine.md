## Setting up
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
### Using the bootstrap file

This file can be edited at your own will to "start" the module, loading drivers with their configuration.
````
use Projom\Storage\Boostrap;

Boostrap::start();
````

### Reseting the engine
````
use Projom\Storage\Database\Engine;

Engine::clear();
````