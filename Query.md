## Definition

### Fetch
Simplified select statement with added filter.

Returns a set of all matching records.<br>
* Example use: `DB::query('User')->fetch('Name', 'John');`
````
public function fetch(string $field, mixed $value, Operator $operator = Operator::EQ): array
````

### Select 
Executes a select statement using all previously added query parts.

Returns a set of all matching records.<br>
The input is either a comma seperated list of fields or an array with fields as values.
* Example input: `'*'`
* Example input: `'Name', 'Age'`
* Example input: `'Name, Age'`
* Example input: `...[ 'Name', 'Age', 'Username' ]`
````
public function select(string ...$fields): array
public function get(string ...$fields): array // Alias method for select
````

### Update
Executes an update statement using joins and filters previously added to the query.

Returns the number of affected rows.<br>
The input is a 1-dimensional array of key-value pairs.<br>
* Example input: `[ 'Username' => null, 'Password' => null ]`
````
public function update(array $fieldsWithValues): int
public function modify(array $fieldsWithValues): int // Alias method for update
````

### Insert
#### Single
Executes a insert statement.

Returns the primary id of the inserted row.<br>
The input array is an array representing a record to be inserted.<br>
* Example input: `[ 'Username' => ' john@... ' ], [ 'Username' => 'jane@...' ], [ ... ]`
````
public function insert(array $fieldsWithValues): int
public function add(array $fieldsWithValues): int // Alias method for insert
````
#### Multiple
Executes a single insert statement for multiple records.

Returns the primary id of the inserted row.<br>
The input array is a 2-dimensional array representing a list of records to be inserted.<br>
* Example input: `[ [ 'Username' => ' john@... ' ], [ 'Username' => 'jane@...' ], [ ... ] ]`
````
public function insertMultiple(array $fieldsWithValues): int
public function addMultiple(array $fieldsWithValues): int // Alias method for insertMultiple
````

### Delete
Executes a delete statement using joins and filters previously added to the query.

Returns the number of affected rows.<br>
Caution: Make sure to add a filter before calling this as it will delete everything not filtered out.
````
public function delete(): int
public function remove(): int // Alias method for delete
````

### Join
Join the current queried table with another table.<br>

The first argument combines the queried current table and the field to join with.<br>
The third argument is the combined table and field of the table to be joined in.<br>
* Example use: `DB::query('User')->joinOn('User.UserID', Join::LEFT, 'UserAccess.UserID');`

The third argument can be left out to create a manual join-on-clause.
* Example use: `DB::query('User')->joinOn('User.UserID = UserAccess.UserID', Join::LEFT);`
````
public function joinOn(
    string $currentCollectionWithField, 
    Join $join, 
    string|null $onCollectionWithField = null
): Query
````

### Filter
Every subsequent call to a filter method adds another "group", and a set of parentheses.

#### filterOnGroup
The first argument is a 2-dimensional array with the inner array representing filters.<br>
* Example input: `[ ['UserID' Operator::IN, [13, 23, 213], LogicalOperator::AND], [...], [...] ]`

````
public function filterOnGroup(
    array $filterGroup,
    LogicalOperator $logicalOperator = LogicalOperator::AND,
): Query
````

#### filterOnList
First argument is a list of key-value pairs representing fields and their corresponding values.<br>
All pairs in the list will use the same operator.<br>
* Example input: `[ 'UserID' => [1, 2, 3], 'Name' => ['John', 'Jane'] ]`

````
public function filterOnList(
    array $fieldsWithValues,
    Operator::EQ,
    LogicalOperator::AND  
): Query
````

#### filterOn
Set a filter on specified field and value to filter on.<br>
* Example use: `DB::query('User')->filterOn('Name', 'John');`
````
public function filterOn(
    string $field,
    mixed $value,
    Operator::EQ,
    LogicalOperator::AND  
): Query
````

### Group

* Example input: `'Name', 'Age'`
* Example input: `'Name, Age'`
* Example input: `...[ 'Name', 'Age', 'Username' ]`

````
public function groupOn(string ...$fields): Query
````

### Order

* Example input: `['Name', 'Username', 'Age']`

````
public function orderOn(array $sortFields): Query
public function sortOn(array $sortFields): Query
````

### Limit

* Example input: `10 / '10'`

````
public function limit(int|string $limit): Query
````

## Query examples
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

// Result: ( Active = 0 AND Deleted = 0 )
$records = DB::query('User')
              ->filterOnList([ 'Active' => 0, 'Deleted' => 0 ])
              ->select('*');
````
````
use Projom\Storage\DB;
use Projom\Storage\Database\Query\LogicalOperator;

// Result: ( Username IS NOT NULL ) OR ( Active = 0 AND Deleted = 0 )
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
### Fetch
````
use Projom\Storage\DB;
Use Projom\Storage\Query\Database\Operator;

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
