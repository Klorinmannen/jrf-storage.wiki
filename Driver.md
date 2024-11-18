# MySQL
## Running queries
Start a query by calling the query method from your prefered interface, such as the MySQLQuery.

When a query is built it will remain with the query builder untill one of the four execution methods is called -Select, Update, Insert or Delete. Once one of these methods have been called on the query is executed.

The query is executed with the connection currently active with the driver.

#### Start query
````
use Projom\Storage\Query\MySQLQuery;

MySQLQuery::query($table);
````
#### Execute a select query
````
use Projom\Storage\Query\MySQLQuery;

MySQLQuery::query($table)->select();
````
#### To change connection
````
use Projom\Storage\Query\MySQLQuery;

MySQLQuery::useConnection($name);
````
#### Transactions
````
use Projom\Storage\Query\MySQLQuery;

MySQLQuery::startTransaction();
MySQLQuery::endTransaction();
MySQLQuery::revertTransaction();
````
#### Your own sql
````
use Projom\Storage\Query\MySQLQuery;

MySQLQuery::sql($sql, $params);
````

# Driver configuration
### Synopsis
The current supported configuration structure to load and set a driver with connections.
````
$config = [ 
   'driver' => 'mysql',
   'options' => [],
   'logger' => null,
   'connections' => [
     [
       'name' => 'connection-name'
       'options' => [], 
       'dsn' => null,
       'username' => 'root',
       'password' => 'root',
       'host' => 'localhost',
       'port' => '3306',
       'database' => 'database-name',
       'charset' => null,
       'collation' => null
     ]
   ]
];
````

## Driver configuration overview
* Driver
* Options - _optional_
* Logger - _optional_
* Connections

### Driver
This is the name of the driver to be loaded and initiated with the given connections. 

There is only one driver available at the moment, "mysql".

### Options
The purpose is to offer a way to dynamically initiate the driver with certain behaviour. Setting driver options as it is loaded.

There is only one option available at the moment.
````
$options = ['return_single_record' => true];
````
If the resulting set only contains one record, that record is returned instead of a list of one record.

### Logger
The module has support for loggers following the PSR-3 standard.

## Connection configuration overview
* name - _optional_
* options - _optional_
* dsn - _optional_
* username - _nullable_
* password - _nullable_
* host - _optional if dsn is set_
* port - _optional if dsn is set_
* database - _optional if dsn is set_
* charset - _optional if dsn is set_
* collation - _optional if dsn is set_

### Name
This is the name, or identifier for this connection. If name is left empty or missing a index number starting at 1 will be set as identifier.

This is the identifier used to change the connection in use by the driver.

### Options
Allows configuration of the connection. At the moment it supports loading a PDO-connection with chosen attributes.
````
$options = [
    'PDO::ATTR_DEFAULT_FETCH_MODE' => 'PDO::FETCH_ASSOC'
];
````

### DSN
Set your own pre-made dsn. 
<br>If this is left empty or missing a dsn will be created from the configuration. 
<br>If a pre-made dsn is set, other configuration values may be left out as the pre-made dsn will be used.

### Username & Password
This is the username and password required to access the database.
<br>If your connection does not require either, set them as null.

### Host, port and database
Connection information to the server where the database is located. 
<br>The name of the database.

### Charset and collation
Used to set the charset and collation for the connection used to interact with the database.

## Formatting
The driver supports formatting records returned from a select statement.
<br>Formats are available through an enum `Projom\Storage\Query\Format`

### Available formats
* `Format::ARRAY`
<br>Returns the resulting set of records as associative arrays.

* `Format::STD_CLASS`
<br>Casts all returned records into stdClass objects.

* `Format::CUSTOM_OBJECT`
<br>Will try to instantiate all returned records into your own class type.

To make `Format::CUSTOM_OBJECT` work the class needs to implement the `Projom\Storage\Query\RecordInterface`.
The `RecordInterface` class forces the implementation of a static factory method `createFromRecord(array $record)`.

The driver will check if a class name is provided, if the provided class name exists and if the provided class implements the `RecordInterface`.

#### Example
````
use Projom\Storage\Query\RecordInterface;

class User implements RecordInterface 
{
    public static function createFromRecord(array $record): object
    {
        return new User($record);
    }
}
````

The formatting is set through the [query builder](https://github.com/Klorinmannen/projom-storage/wiki/QueryBuilder#format).
