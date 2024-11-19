# The projom storage module
## Synopsis 

Configuring the engine, setting up a driver with a connection.
````
use Projom\Storage\Engine;

$config = [ 
   'driver' => 'mysql',
   'connections' => [
      [
         'name' => 'connection-name',
         'username' => 'root',
         'password' => 'root',
         'host' => 'localhost',
         'port' => '3306',
         'database' => 'database-name'
      ]
   ]
];

Engine::start();
Engine::loadDriver($config);
````
Using the SQL query builder through the MySQL interface.
````
use Projom\Storage\Query\MySQLQuery;
use Projom\Storage\SQL\Util\Filter;
use Projom\Storage\SQL\Util\Join;
use Projom\Storage\SQL\Util\Operator;

// Add a user
$userID = MySQLQuery::query('User')->insert(['Username' => 'jane.doe@example.com', 
                                             'Name' => 'Jane',
                                             'Lastname' => 'Doe']);

// Select a user
$users = MySQLQuery::query('User')->filterOn('UserID', $userID)->select();

// Update a user
MySQLQuery::query('User')->filterOn('UserID', $userID)->update(['Username' => 'a new username']);

// Delete a user
MySQLQuery::query('User')->filterOn('UserID', $userID)->delete();
````
Using the MySQL model.
````
use Projom\Storage\Model\MySQLModel;

class User
{
   use MySQLModel;

   // Abstract method
   public function primaryField(): string
   {
      return 'UserID';
   }
}

$user = new User();

// Add a user
$userID = $user->create($newUser);

// Find that user
$userRecord = $user->find($userID);

// Update that user
$user->update($UserID, $data);

// Delete that user
$user->delete($userID);

// Clone that user
$userRecordClone = $user->clone($userID);
````
Usage [examples](https://github.com/Klorinmannen/projom-storage/wiki/QueryBuilder#query-examples).

## Description 
The projom storage module provides a sql query builder and a mysql model with a set of methods to query a database.
The goal is to provide a simple and easy-to-use interface for database interactions.

The mysql model provides an easy way to create a "repository"-like pattern 
and can easily be used together with dependency injection and is easy to mock.
The model makes use of the sql query builder to execute quries.

The module has four core concepts
* An engine
* Drivers
* Connections
* Query builder

The engine is responsible for the drivers, loading and using them. Before the engine can be used the engine has to be started and have at least one driver loaded. The drivers are responsible for creating and executing each query constructed by a query builder. Each driver can be configured to hold multiple connections, connecting to multiple databases. However only one connection may be active at the time.

When constructing a query with the query builder, the active driver within the engine will inject itself into the query builder. The connection active with the driver at the moment of constructing will be used to execute the query.

Driver dispatch calls can be made to the engine directly, however the preferred way is to use a designated query interface. Such as the MySQLQuery or MySQLModel classes.

## Notations
The module uses ::create factory method on objects instead of calling new directly.

The mysql driver makes use of PDO for its connections.

## Future work
### MySQL/MariaDB
See [issues](https://github.com/Klorinmannen/projom-storage/issues)

### SQLite
* To be implemented

### JSON
* To be implemented 

## Need help?
Need help? Start a discussion.<br>
Want a change? Start a discussion.<br>
