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

DB::query($collection)->fetch($field, $value, $operator);
DB::query($collection)->select($fields);
DB::query($collection)->get(fields);

DB::query($collection)->insert($fields);
DB::query($collection)->add(fields);

DB::query($collection)->insertMultiple([$fields]);
DB::query($collection)->addMultiple([$fields]);

DB::query($collection)->update($fields);
DB::query($collection)->modify($fields);

DB::query($collection)->delete();
DB::query($collection)->destroy();

DB::query($collection)->joinOn($currentCollectionWithField, $join, $onCollectionWithField);
DB::query($collection)->groupOn($fields);

DB::query($collection)->orderOn($fields);
DB::query($collection)->sortOn($fields);

DB::query($collection)->limit($limit);

DB::query($collection)->filterOnGroup($filterGroup, $operator, $logicalOperator);
DB::query($collection)->filterOnList($filterList, $operator, $logicalOperator);
DB::query($collection)->filterOn($field, $value, $operator, $logicalOperator);

DB::sql($sql, $params);

DB::startTransaction();
DB::endTransaction();
DB::revertTransaction();
````
Usage [examples](https://github.com/Klorinmannen/projom-storage/wiki/Query-examples).

## Description 
The projom storage module provides a query builder with a set of methods to query a data store with the goal to provide a simple and easy-to-use interface.

The module uses an engine which loads drivers, the drivers are in turn responsible for the execution of each query made.

When a query is inititated the query builder is created with the driver currently in use by the engine.

## Notations
The module uses ::create factory method on objects instead of calling new directly.

For database access a PDO is used.

## Future work
### MySQL/MariaDB
* Variable/Custom return objects
* Set meta field defaults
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


