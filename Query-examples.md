## Query recipes
### Common procedures
````
use Projom\Storage\DB;
Use Projom\Storage\Database\Query\Operator;

// Jane creates an account
$userID = DB::query('User')->insert([[ 'Username' => 'Jane.doe@example.com',
                                       'Firstname' => 'Jane', 
                                       'Lastname' => 'Doe' ]]);

// Find Janes account
$records = DB::query('User')
             ->filterOn([ 'UserID' => $userID ])
             ->select([ 'UserID', 'Username' ]);

// John hacks Janes account
$affectedRows = DB::query('User')
                  ->filterOn([ 'UserID' => '$userID' ])
                  ->update([ 'Firstname' => 'John', 'Password' => 'password' ]);

// Remove Janes account because John hacked it
$affectedRows = DB::query('User')->filterOn([ 'UserID' => $userID ])->delete();
````

### Transactions
````
use Projom\Storage\DB;

try {

    // Example adding users.

    DB::startTransaction();

    $users = [ [ ... ], [ ... ], [ ... ], [ ... ] ];

    $userIDs = [];
    foreach ($users as $user)
        $userIDs[] = DB::query('User')->insert([$user]);

    $userAccessRecords = [];
    foreach ($userIDs as $userID)
        $userAccessRecords[] = [ 'UserID' => $userID, 'Role' => Role::user ];

    // Update records.
    DB::query('UserAccess')->insert($userAccessRecords);

    DB::endTransaction();

} catch (\Exception $e) {
    DB::revertTransaction();
    // Handle exception however you want.
}

````

### Stack filters
````
use Projom\Storage\DB;
Use Projom\Storage\Database\Query\Operator;
use Projom\Storage\Database\Query\LogicalOperator;

// Update records Deleted = -1 and Active = 0.
// Where: (Username IS NOT NULL AND Name NOT IN (admin, system) AND Active <> 0 and Deleted = 0)
$affectedRows = DB::query('User')
                  ->filterOn([ 'Username' => null ], Operator::NOT_NULL)
                  ->filterOn([ 'Name' => [ 'admin', 'system' ] ], Operator::NOT_IN)
                  ->filterOn([ 'Active' => 0 ], Operator::NE)
                  ->filterOn([ 'Deleted' => 0 ], Operator::EQ)
                  ->update([ 'Deleted' => -1, 
                             'Active' => 0 ]);

// Find all inactive or deleted users
$records = DB::query('User')
              ->filterOn([ 'Active' => 0 ], logicalOperator: LogicalOperator::OR)
              ->filterOn([ 'Deleted' => 0 ])
               ->select('*');

````
### Group filters
````
use Projom\Storage\DB;
Use Projom\Storage\Database\Query\Operator;
use Projom\Storage\Database\Query\LogicalOperator;

// Find all user records.
// Where: ((Active = 0 AND Deleted = 0) OR (Username IS NOT NULL AND Password IS NOT NULL))
$records = DB::query('User')
              ->filterOn([ 'Active' => 0 ])
              ->filterOn([ 'Deleted' => 0 ], logicalOperator: LogicalOperator::OR)
              ->filterOn([ 'Username' => null, 'Passoword' => null ], Operator::NOT_NULL, groupFilter: true)
              ->select('*');
````
### Multiple records
````
use Projom\Storage\DB;
Use Projom\Storage\Database\Query\Operator;

$users = [
    [ 'Username' => 'john.doe@example.com', 'Password' => 1234 ],
    [ 'Username' => 'jane.doe@example.com', 'Password' => 1234 ]
];

// One single statement.
$firstInsertedUserID = DB::query('User')->insert($users);

// Running one statement per record inserted, allows for more work to be done.
$userIDs = [];
foreach ($users as $user)
    $userIDs[] = DB::query('User')->insert([$user]);

DB::query('User')->filterOn([ 'UserID' => $userIDs ], Operator::IN)->select('*');

DB::query('User')->filterOn([ 'UserID' => $userIDs ], Operator::IN)->update([ 'Active' => -1 ]);

DB::query('User')->filterOn([ 'UserID' => $userIDs ], Operator::IN)->delete();
````
### Joins
````
use Projom\Storage\DB;
use Projom\Storage\Database\Query\Join;

DB::query('User')->joinOn('User.UserID', Join::INNER, 'UserAccess.UserID');

DB::query('User')->joinOn('User.UserID = UserAccess.UserID', Join::INNER);

````
### Aggregate functions
````
use Projom\Storage\DB;

DB::query('User')->select('COUNT(*)');

DB::query('User')->select('Username', 'MAX(UserID)');

DB::query('User')->select(['UserID', 'MIN(CreatedAt)']);

````
## Fetch
````
use Projom\Storage\DB;
Use Projom\Storage\Query\Database\Operator;

DB::query('User')->fetch('Username', 'John.doe@example.com');

DB::query('User')->fetch('Firstname', [ 'Jane', 'John' ], Operator::IN);
````

## Your own sql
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
