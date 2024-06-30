# Examples

### Start the engine and load a driver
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

#### Or use the bootstrap file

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

### Query procedures
````
use Projom\Storage\DB;
Use Projom\Storage\Query\Operator;

// Jane creates an account
$userID = DB::query('User')->add([ 'Username' => 'Jane.doe@example.com',
                                   'Firstname' => 'Jane', 
                                   'Lastname' => 'Doe' ]);

// Find Janes account
$records = DB::query('User')
             ->filterOn(Operator::EQ, [ 'UserID' => $userID ])
             ->get([ 'UserID', 'Username' ]);

// John hacks Janes account
$affectedRows = DB::query('User')
                  ->filterOn(Operator::EQ, [ 'UserID' => '$userID' ])
                  ->modify([ 'Firstname' => 'John', 'Password' => 'password' ]);

// Remove Janes account because John hacked it
$affectedRows = DB::query('User')->filterOn(Operator::EQ, [ 'UserID' => $userID ])->remove();
````
### Stacking filters
````
use Projom\Storage\DB;
Use Projom\Storage\Query\Operator;
use Projom\Storage\Database\Query\LogicalOperator;

// Update Users to be inactive and deleted
// Where Username is not null, Name is not admin or system, Active is not 0 and Deleted is 0
$affectedRows = DB::query('User')
                  ->filterOn(Operator::NOT_NULL, [ 'Username' => null ])
                  ->filterOn(Operator::NOT_IN, [ 'Name' => [ 'admin', 'system' ] ])
                  ->filterOn(Operator::NE, [ 'Active' => 0 ])
                  ->filterOn(Operator::EQ, [ 'Deleted' => 0 ])
                  ->modify([ 'Deleted' => -1, 
                             'Active' => 0 ]);

// Find all inactive or deleted users
$records = DB::query('User')
              ->filterOn(Operator::EQ, [ 'Active' => 0 ])
              ->filterOn(Operator::EQ, [ 'Deleted' => 0 ], LogicalOperator::OR)
               ->get([ 'Deleted' => -1, 
                       'Active' => 0 ]);

````
### Multiple records
````
use Projom\Storage\DB;
Use Projom\Storage\Query\Operator;

$users = [
    [ 'Username' => 'john.doe@example.com', 'Password' => 1234 ],
    [ 'Username' => 'jane.doe@example.com', 'Password' => 1234 ]
];

$userIDs = [];
foreach ($users as $user)
    $userIDs[] = DB::query('User')->add($user);

DB::query('User')->filterOn(Operator::IN, [ 'UserID' => $userIDs ])->get('*');

DB::query('User')->filterOn(Operator::IN, [ 'UserID' => $userIDs ])->modify([ 'Active' => -1 ]);

DB::query('User')->filterOn(Operator::IN [ 'UserID' => $userIDs ])->remove();
````
### Fetch
````
use Projom\Storage\DB;
Use Projom\Storage\Query\Operator;

DB::query('User')->fetch('Username', 'John.doe@example.com');

DB::query('User')->fetch('Firstname', [ 'Jane', 'John' ], Operator::IN);
````
### Your own sql
````
use Projom\Storage\DB;

$params = [ 'user_id' => 1 ];

$sql = 'SELECT User.Username, UserAccess.Role';
$sql .= ' FROM User';
$sql .= ' INNER JOIN UserAccess ON User.UserID = UserAccess.UserID';
$sql .= ' WHERE User.UserID = :user_id';

$records = DB::sql($sql, $params);
````
````
use Projom\Storage\DB;

$sql = 'SELECT *';
$sql .= ' FROM User';

$records = DB::sql($sql);
````
