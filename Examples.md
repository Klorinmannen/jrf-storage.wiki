# Examples

### Load a driver
````
use Projom\Storage\Database\Engine;

Engine::loadDriver([
	'driver' => 'mysql',
	'host' => 'localhost',
	'port' => '3306',
	'dbname' => 'dbname',
	'username' => 'username',
	'password' => 'password'
]);
````

### Query procedures
````
use Projom\Storage\DB;
Use Projom\Storage\Query\Operators;

// Jane creates an account
$userID = DB::query('User')->add([ 'Username' => 'Jane.doe@example.com',
                                   'Firstname' => 'Jane', 
                                   'Lastname' => 'Doe' ]);

// Find Janes account
$records = DB::query('User')
             ->filterOn(Operators::EQ, [ 'UserID' => $userID ])
             ->get([ 'UserID', 'Username' ]);

// John hacks Janes account
$affectedRows = DB::query('User')
                  ->filterOn(Operators::EQ, [ 'UserID' => '$userID' ])
                  ->modify([ 'Firstname' => 'John', 'Password' => 'password' ]);

// Remove Janes account because John hacked it
$affectedRows = DB::query('User')->filterOn(Operators::EQ, [ 'UserID' => $userID ])->remove();
````
### Stacking filters
````
use Projom\Storage\DB;
Use Projom\Storage\Query\Operators;
use Projom\Storage\Database\Query\LogicalOperators;

// Update Users to be inactive and deleted
// Where Username is not null, Name is not admin or system, Active is not 0 and Deleted is 0
$affectedRows = DB::query('User')
                  ->filterOn(Operators::NOT_NULL, [ 'Username' => null ])
                  ->filterOn(Operators::NOT_IN, [ 'Name' => [ 'admin', 'system' ] ])
                  ->filterOn(Operators::NE, [ 'Active' => 0 ])
                  ->filterOn(Operators::EQ, [ 'Deleted' => 0 ])
                  ->modify([ 'Deleted' => -1, 
                             'Active' => 0 ]);

// Find all inactive or deleted users
$records = DB::query('User')
              ->filterOn(Operators::EQ, [ 'Active' => 0 ])
              ->filterOn(Operators::EQ, [ 'Deleted' => 0 ], LogicalOperators::OR)
               ->get([ 'Deleted' => -1, 
                       'Active' => 0 ]);

````
### Multiple records
````
use Projom\Storage\DB;
Use Projom\Storage\Query\Operators;

$users = [
    [ 'Username' => 'john.doe@example.com', 'Password' => 1234 ],
    [ 'Username' => 'jane.doe@example.com', 'Password' => 1234 ]
];

$userIDs = [];
foreach ($users as $user)
    $userIDs[] = DB::query('User')->add($user);

DB::query('User')->filterOn(Operators::IN, [ 'UserID' => $userIDs ])->get('*');

DB::query('User')->filterOn(Operators::IN, [ 'UserID' => $userIDs ])->modify([ 'Active' => -1 ]);

DB::query('User')->filterOn(Operators::IN [ 'UserID' => $userIDs ])->remove();
````
### Fetch
````
use Projom\Storage\DB;
Use Projom\Storage\Query\Operators;

DB::query('User')->fetch('Username', 'John.doe@example.com');

DB::query('User')->fetch('Firstname', [ 'Jane', 'John' ], Operators::IN);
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
