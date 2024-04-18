# The projom-storage module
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
For more information on how to use the DB interface go to the [examples](https://github.com/Klorinmannen/projom-storage/wiki/Examples) page.

## Description 
The projom-storage module provides a set of methods and conventions to query a data store with an easy to understand and easy to use interface.

The code of this module aims to be easy read and follow with few abstractions and easy to understand conventions.

The module uses an engine, the engine is responsible for loading drivers and calling the driver in use for actuall execution of the query. The drivers contains implementations for executing various queries. 

The engine can have more than one driver set at a time and can be changed during execution.

Each driver has its own connection to the data store to execute queries on it. The connection for databases are made through a PDO object. The PDO is owned by the driver.

Quries are built with a query builder, utilizing the driver currently used by the engine. The goal of the query builder is to be generalized so it can be used for multiple different data stores. 

The module aims to be lightweight without any third party dependencys.

## Notations
The module uses ::create factory method on objects instead of calling new directly.

Example
````
use Projom\Storage\Database;

Database::create($driver);
````
## Future work
### MySQL/MariaDB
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

## Help!!!
Need help? Start a discussion.<br>
Want a change? Start a discussion and create a issue.<br>
See something not working as it should? createt a issue.

## Storage
#### Projom\Storage\Database;
#### Projom\Storage\DB;

## Database
#### Projom\Storage\Database\DriverInterface;
#### Projom\Storage\Database\Drivers;
#### Projom\Storage\Database\Engine;
#### Projom\Storage\Database\Query;
#### Projom\Storage\Database\SourceInterface;

## Driver
#### Projom\Storage\Database\Driver\MySQL;
#### Projom\Storage\Database\Driver\MySQL\Column;
#### Projom\Storage\Database\Driver\MySQL\Filter;
#### Projom\Storage\Database\Driver\MySQL\Set;
#### Projom\Storage\Database\Driver\MySQL\Statement;
#### Projom\Storage\Database\Driver\MySQL\Table;
#### Projom\Storage\Database\Driver\MySQL\Util;

## Query
#### Projom\Storage\Database\Query\AccessorInterface;
#### Projom\Storage\Database\Query\Collection;
#### Projom\Storage\Database\Query\Field;
#### Projom\Storage\Database\Query\Filter;
#### Projom\Storage\Database\Query\LogicalOperators;
#### Projom\Storage\Database\Query\Operators;
#### Projom\Storage\Database\Query\Util;
#### Projom\Storage\Database\Query\Value;

## Source
#### Projom\Storage\Database\Source\DNS;
#### Projom\Storage\Database\Source\Factory;
#### Projom\Storage\Database\Source\PDOSource;
