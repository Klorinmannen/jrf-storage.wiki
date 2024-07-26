## Query recipes
### Common procedures
````
use Projom\Storage\DB;
Use Projom\Storage\Database\Query\Operator;

// Jane creates an account
$userID = DB::query('User')->insert([ 'Username' => 'Jane.doe@example.com',
                                      'Firstname' => 'Jane', 
                                      'Lastname' => 'Doe' ]);

// Find Janes account
$records = DB::query('User')
             ->filterOn('UserID', $userID)
             ->select([ 'UserID', 'Username' ]);

// John hacks Janes account
$affectedRows = DB::query('User')
                  ->filterOn('UserID', '$userID')
                  ->update([ 'Firstname' => 'John', 'Password' => 'password' ]);

// Remove Janes account because John hacked it
$affectedRows = DB::query('User')
                   ->filterOn('UserID', $userID)
                   ->delete();
````
### Filters
````
use Projom\Storage\DB;
use Projom\Storage\Database\Query\Filter;
Use Projom\Storage\Database\Query\Operator;
use Projom\Storage\Database\Query\LogicalOperator;

// Result: ( ( Username IS NOT NULL ) AND ( Name NOT IN ( admin, system ) ) AND ( Active <> 0 ) AND ( Deleted = 0 ) )
$affectedRows = DB::query('User')
                  ->filterOn('Username', null, Operator::IS_NOT_NULL)
                  ->filterOn('Name', ['admin', 'system'], Operator::NOT_IN)
                  ->filterOn('Active', 0, Operator::NE)
                  ->filterOn('Deleted', 0, Operator::EQ)
                  ->update([ 'Deleted' => -1, 
                             'Active' => 0 ]);
````
````
use Projom\Storage\DB;
use Projom\Storage\Database\Query\Filter;
Use Projom\Storage\Database\Query\Operator;
use Projom\Storage\Database\Query\LogicalOperator;

$filterIsNotNull = Filter::build('Username', null, Operator::IS_NOT_NULL);
$filterNotIn = Filter::build('Name', ['admin', 'system'], Operator::NOT_IN);

$filterNE = Filter::build('Active', 0, Operator::NE);
$filterEQ = Filter::build('Deleted', 0);

// Result: ( ( Username IS NOT NULL AND Name NOT IN ( admin, system ) ) OR ( Active <> 0 AND Deleted = 0 ) )
$affectedRows = DB::query('User')
                  ->filterOnGroup(Filter::combine($filterIsNotNull, $filterNotIn))
                  ->filterOnGroup(Filter::combine($filterNE, $filterEQ), LogicalOperator::OR)
                  ->update([ 'Deleted' => -1, 
                             'Active' => 0 ]);
````
````
use Projom\Storage\DB;
use Projom\Storage\Database\Query\LogicalOperator;

// Result: ( Active = 0 OR Deleted = 0 )
$records = DB::query('User')
              ->filterOnList([ 'Active' => 0, 'Deleted' => 0 ], logicalOperator: LogicalOperator::OR)
              ->select('*');
````
````
use Projom\Storage\DB;
use Projom\Storage\Database\Query\LogicalOperator;

// Result: ( Username IS NOT NULL ) AND ( Active = 0 OR Deleted = 0 )
$records = DB::query('User')
              ->filterOn('Username', null, Operator::IS_NOT_NULL)
              ->filterOnList([ 'Active' => 0, 'Deleted' => 0 ], logicalOperator: LogicalOperator::OR)
              ->select('*');
````
````
use Projom\Storage\DB;
use Projom\Storage\Database\Query\Filter;
Use Projom\Storage\Database\Query\Operator;
use Projom\Storage\Database\Query\LogicalOperator;

$filterEQ = Filter::buildGroup(['Active' => 0, 'Deleted' => 0], logicalOperator: LogicalOperator::OR);
$filterNotNull = Filter::buildGroup(['Username' => null, 'Passoword' => null], Operator::IS_NOT_NULL);

// Result: ( ( Active = 0 OR Deleted = 0 ) OR ( Username IS NOT NULL AND Password IS NOT NULL ) )
$records = DB::query('User')
              ->filterOnGroup($filterEQ)
              ->filterOnGroup($filterNotNull, logicalOperator::OR)
              ->select('*');
````
````
use Projom\Storage\DB;
use Projom\Storage\Database\Query\Filter;
Use Projom\Storage\Database\Query\Operator;
use Projom\Storage\Database\Query\LogicalOperator;

$filterEQ = Filter::buildGroup(['Active' => 0, 'Deleted' => 0], logicalOperator: LogicalOperator::OR);
$filterNotNull = Filter::buildGroup(['Username' => null, 'Passoword' => null], Operator::IS_NOT_NULL);

// Result: ( Active = 0 OR Deleted = 0 AND Username IS NOT NULL AND Password IS NOT NULL )
$records = DB::query('User')
              ->filterOnGroup(Filter::combine(...$filterEQ, ...$filterNotNull))
              ->select('*');
````
### Insert records
````
use Projom\Storage\DB;
Use Projom\Storage\Database\Query\Operator;

$users = [
    [ 'Username' => 'john.doe@example.com', 'Password' => 1234 ],
    [ 'Username' => 'jane.doe@example.com', 'Password' => 1234 ]
];

// Single statement
$firstInsertedUserID = DB::query('User')->insertMultiple($users);
````
````
use Projom\Storage\DB;
Use Projom\Storage\Database\Query\Operator;

$users = [
    [ 'Username' => 'john.doe@example.com', 'Password' => 1234 ],
    [ 'Username' => 'jane.doe@example.com', 'Password' => 1234 ]
];

// Multiple statements, allows for more work to be done.
$userIDs = [];
foreach ($users as $user)
    $userIDs[] = DB::query('User')->insert($user);

DB::query('User')->filterOn('UserID', $userIDs, Operator::IN)->select('*');
DB::query('User')->filterOn('UserID', $userIDs, Operator::IN)->update([ 'Active' => -1 ]);
DB::query('User')->filterOn('UserID', $userIDs, Operator::IN)->delete();
````
### Transactions
````
use Projom\Storage\DB;

try {

    // Example adding users with access.

    DB::startTransaction();

    $users = [ [ ... ], [ ... ], [ ... ], [ ... ] ];

    $userIDs = [];
    foreach ($users as $user)
        $userIDs[] = DB::query('User')->insert($user);

    $userAccessRecords = [];
    foreach ($userIDs as $userID)
        $userAccessRecords[] = [ 'UserID' => $userID, 'Role' => Role::user ];

    DB::query('UserAccess')->insert($userAccessRecords);

    DB::endTransaction();

} catch (\Exception $e) {
    DB::revertTransaction();
    // Handle exception however you want.
}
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
