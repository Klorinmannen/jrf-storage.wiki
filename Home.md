# The projom storage module
## Synopsis
````
use Projom\Storage\Database\Engine;
use Projom\Storage\DB;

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
The projom storage module provides a set of methods and conventions to query a data store with a simple and easy to use interface.

The module uses an engine, the engine is responsible calling the driver in use for actuall execution of the query. The drivers contains implementations for executing various queries. The engine can have more than one driver set at a time.

Quries are built with a query builder, utilizing the driver currently used by the engine.

The module aims to be easy to use, simple and lightweight.

## Notations
The module uses ::create factory method on objects instead of calling new directly.

For database access a PDO is used.

## Future work
### MariaDB (MySQL)
* Sorting records
* Limit
* Grouping
* Nested filters
* Joins
* Transactions
* Variable/Custom return objects
* Set meta fields defaults depending on operations

### SQLite
* To be implemented

### JSON
* To be implemented 

## Need help?
Need help? Start a discussion.<br>
Want a change? Start a discussion and create a issue.<br>
See something not working as it should? create a issue.


