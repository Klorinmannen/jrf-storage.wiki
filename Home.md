# The projom storage module
## Synopsis
````
use Projom\Storage\Database\Engine;
use Projom\Storage\DB;

Engine::start();

$config = [ 
   'driver' => 'mysql',
   'database' => 'my-site-db'
   'host' => 'localhost',
   'port' => '3306',
   'username' => 'root',
   'password' => 'root',
   ...
];

Engine::loadDriver($config);

DB::query($collection)->add($fields);
DB::query($collection)->filterOn($operator, $filters)->get($fields);
DB::query($collection)->filterOn($operator, $filters)->modify($fields);
DB::query($collection)->filterOn($operator, $filters)->remove();
DB::query($collection)->fetch($field, $value, $operator);
DB::sql($sql, $params);
````
Usage [examples](https://github.com/Klorinmannen/projom-storage/wiki/Examples).

## Description 
The projom storage module provides a query builder with a set of methods to query a data store with the goal to provide a simple and easy-to-use interface.

The module uses an engine which loads drivers, the drivers are in turn responsible for the execution of each query made.

When a query is inititated the query builder is created with the driver currently in use by the engine.

## Notations
The module uses ::create factory method on objects instead of calling new directly.

For database access a PDO is used.

## Future work
### MySQL/MariaDB
* Sorting records
* Grouping
* Nested filters
* Joins
* Transactions
* Variable/Custom return objects
* Set meta fields defaults depending on operations
* Schema query
* Query multiple

### SQLite
* To be implemented

### JSON
* To be implemented 

## Need help?
Need help? Start a discussion.<br>
Want a change? Start a discussion and create a issue.<br>
See something not working as it should? create a issue.


