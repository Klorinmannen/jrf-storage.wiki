# Class overview

## Constructing
````
public function __construct(
    null|DriverBase $driver,
    array $collections,
    LoggerInterface $logger = new NullLogger()
)
````

## Format
Adds formatting for the resulting selected set.
<br>Formatting options are available through the enum `Projom\Storage\Query\Format`

When a format is set, the driver will try to format each record in the returned set accordingly.

Supported formats
* ``Format::ARRAY`` - _default_
* ``Format::STD_CLASS``
* ``Format::CUSTOM_OBJECT``

To use ``FORMAT::CUSTOM_OBJECT`` the class is required to implement an interface.
<br>Example
````
use Projom\Storage\Query\Format;
use Projom\Storage\Query\RecordInterface;

class User implements RecordInterface 
{
    public static function createFromRecord(array $record): object
    {
        return new User($record);
    }
}

QueryBuilder->formatAs(Format::CUSTOM_OBJECT, User::class);
````

Method signature
````
public function formatAs(Format $format, mixed $args): QueryBuilder
````
## Fetch
Executes a simplified select statement with an added filter.
<br>Returns a set of all matching records.

Operators are available through the enum ``Projom\Storage\SQL\Util\Operator``

Example use: `QueryBuilder->fetch('Name', 'John');`

Method signature
````
public function fetch(string $field, mixed $value, Operator $operator = Operator::EQ): null|array|object
````

## Select 
Executes a select statement using all previously added query parts.
<br>Returns a set of all matching records.

The input is either a comma seperated list of fields or an array with fields as values.
* Example input: `'*'`
* Example input: `'Name', 'Age'`
* Example input: `'Name, Age'`
* Example input: `...[ 'Name', 'Age', 'Username' ]`

An empty input results in `SELECT *`

Example use: ``QueryBuilder->select();``

Method signature
````
public function select(string ...$fields): array
public function get(string ...$fields): array // Alias method for select
````

## Update
Executes an update statement using joins and filters previously added to the query.
<br>Returns the number of affected rows.

The input is a associative array with key-value pairs.
<br>Example input: `[ 'Username' => null, 'Password' => null ]`

Method signature
````
public function update(array $fieldsWithValues): int
public function modify(array $fieldsWithValues): int // Alias method for update
````

## Insert
### Single
Executes a insert statement.
<br>Returns the primary id of the inserted row.

The input array is representing the record to be inserted.
<br>Example input: `[ 'Username' => ' john.doe@example.com', 'Firstname' => 'John', 'Lastname' => 'Doe' ]`

Method signature
````
public function insert(array $fieldsWithValues): int
public function add(array $fieldsWithValues): int // Alias method for insert
````
### Multiple
Executes a single insert statement for multiple records.
<br>Returns the primary id of the first inserted row.

The input array is a 2-dimensional array representing a list of records to be inserted.
<br>Example input: `[ [ 'Username' => ' john.doe@example.com', ... ], [ 'Username' => 'jane.doe@example.com', ... ], [ ... ] ]`

Method signature
````
public function insertMultiple(array $fieldsWithValues): int
public function addMultiple(array $fieldsWithValues): int // Alias method for insertMultiple
````

## Delete
Executes a delete statement using joins and filters previously added to the query.
<br>Returns the number of affected rows.

**Caution**: Make sure to add a filter before calling this method; as it will delete everything not filtered in/out.

Method signature
````
public function delete(): int
public function destroy(): int // Alias method for delete
````

## Join
Join the current queried table with other tables.<br>

The first argument combines the queried current table and the field to join with.
<br>The third argument is the combined table and field of the table to be joined in.
<br>Example use: `QueryBuilder->joinOn('User.UserID', Join::LEFT, 'UserAccess.UserID');`

The third argument can be left out to create a manual join-on-clause.
<br>Example use: `QueryBuilder->joinOn('User.UserID = UserAccess.UserID', Join::LEFT);`

Method signature
````
public function joinOn(
    string $currentCollectionWithField, 
    Join $join, 
    string|null $onCollectionWithField = null
): QueryBuilder
````

## Filter
A filter is the where-part of your sql statement; like so ``WHERE SomeField = :some_value_1``

Every filter has a logical operator as its last component. This logical operator glues the current filter with the previous filter within its group. Calling a filter method glues groups of filters together.

Every subsequent call to a filter method adds another "group" and a set of parentheses. 

A filter with its compnents
````
$filter = [$field, $operator, $value, $logicalOperator];
````
Internal representation after calling the ``filter`` method
````
$filters[] = [[[$field, $operator, $value, $logicalOperator]], $logicalOperator];
````

Make use of the sql utility methods to create a filter or a list of filters or combine.
````
use Projom\Storage\SQL\Util\Filter;

$filter = Filter::build($field, $value)
$eqFilter = Filter::eq($field, $value);
$combinedFilters = Filter::combine($filter, $eqFilter);

$filters = Filter::list($fieldsWithvalues);
````

### filterOnFields
First argument is an array of key-value pairs representing fields and their corresponding values.
<br>All pairs in the list will use the same operator.

Example
````
use Projom\Storage\SQL\Util\Operator;
$fieldsWithValues = [ 'UserID' => [1, 2, 3], 'Name' => ['John', 'Jane'] ];
$queryBuilder->filterOnFields($fieldsWithValues, Operator::IN);
````

Method signature
````
public function filterOnFields(
    array $fieldsWithValues,
    Operator::EQ,
    LogicalOperator::AND  
): QueryBuilder
````

### filterList
Filter with a pre-made list of filters.
<br>The first argument is a 2-dimensional array with the inner array representing filters.

Example
````
use Projom\Storage\SQL\Util\Filter;
$filterList = Filter::list($fieldsWithValues):
$queryBuilder->filterList($filterList);
````

Method signature
````
public function filterList(array $filters, LogicalOperator $logicalOperator = LogicalOperator::AND): QueryBuilder
````
### filterOn
Set a filter on specified field and value to filter on.

Example: `QueryBuilder->filterOn('Name', 'John');`

Method signature
````
public function filterOn(
    string $field,
    mixed $value,
    Operator::EQ,
    LogicalOperator::AND  
): QueryBuilder
````
### filter
Filter your query with a pre-made filter.

Example: 
````
use Projom\Storage\SQL\Filter;
$filter = Filter::in('UserID', [13, 23, 213]);
QueryBuilder->filter($filter);
````

Method signature
````
public function filter(array $filter, LogicalOperator::AND): QueryBuilder
````
## Group
The input is the list of fields to group on.

Example input
* `'Name', 'Age'`
* `'Name, Age'`
* `...[ 'Name', 'Age', 'Username' ]`

Method signature
````
public function groupOn(string ...$fields): QueryBuilder
````

## Order
The input is an array of key-value pairs. What field to order on and how to order that field.

Example
````
use Projom\Storage\SQL\Util\Sort;
$order = ['Name' => Sort::ASC, 'Username' => Sort::DESC, 'Age' => Sort::DESC];
$queryBuilder->orderOn($order);
````
Method signature
````
public function orderOn(array $sortFields): QueryBuilder
public function sortOn(array $sortFields): QueryBuilder // Alias method for orderOn
````

## Limit
The input must be a positive integer.

Example input: `10`

Method signature
````
public function limit(int $limit): QueryBuilder
````

## Offset
The input must be a positive integer.

Example input: `25`

Method signature
````
public function offsett(int $limit): QueryBuilder
````

# Query examples
## Common procedures

Using the MySQLQuery interface.
````
use Projom\Storage\MySQL;
Use Projom\Storage\SQL\Util\Operator;

// Insert - Jane creates an account.
$userID = MySQLQuery::query('User')->insert(['Username' => 'Jane.doe@example.com',
                                             'Firstname' => 'Jane', 
                                             'Lastname' => 'Doe']);

// Select - Find Janes account.
$records = MySQLQuery::query('User')->filterOn('UserID', $userID)->select();

// Update - John hacks Janes account.
MySQLQuery::query('User')
    ->filterOn('UserID', '$userID')
    ->update([ 'Firstname' => 'John', 'Password' => 'password' ]);

// Delete - Remove Janes account because John hacked it.
QueryBuilder::create($driver, 'User')->filterOn('UserID', $userID)->delete();
````

## Filters
````
use Projom\Storage\Query\MySQLQuery;
use Projom\Storage\SQL\Util\Filter;
Use Projom\Storage\SQL\Util\Operator;
use Projom\Storage\SQL\Util\LogicalOperator;

// Result: ( ( Username IS NOT NULL ) AND ( Name NOT IN ( admin, system ) ) AND ( Active <> 0 ) AND ( Deleted = 0 ) )
MySQLQuery::query('User')
    ->filterOn('Username', null, Operator::IS_NOT_NULL)
    ->filterOn('Name', ['admin', 'system'], Operator::NOT_IN)
    ->filterOn('Active', 0, Operator::NE)
    ->filterOn('Deleted', 0, Operator::EQ)
    ->update(['Deleted' => -1, 
              'Active' => 0]);
````
````
use Projom\Storage\Query\MySQLQuery;
use Projom\Storage\SQL\Util\Filter;
Use Projom\Storage\SQL\Util\Operator;
use Projom\Storage\SQL\Util\LogicalOperator;

$filterIsNotNull = Filter::isNotNull('Username');
$filterNotIn = Filter::notIn('Name', ['admin', 'system']);
$filterNE = Filter::ne('Active', 0);
$filterEQ = Filter::eq('Deleted', 0);

$filterList1 = Filter::combine($filterIsNotNull, $filterNotIn);
$filterList2 = Filter::combine($filterNE, $filterEQ);

// Result: ( ( Username IS NOT NULL AND Name NOT IN ( admin, system ) ) OR ( Active <> 0 AND Deleted = 0 ) )
MySQLQuery::query('User')
    ->filterList($filterList1)
    ->filterList($filterList2, LogicalOperator::OR)
    ->update(['Deleted' => -1, 
              'Active' => 0]);
````
````
use Projom\Storage\Query\MySQLQuery;
use Projom\Storage\SQL\Util\LogicalOperator;

// Result: ( Active = 0 AND Deleted = 0 )
$records = MySQLQuery::query('User')
           ->filterOnFields([ 'Active' => 0, 'Deleted' => 0 ])
           ->select('*');
````
````
use Projom\Storage\Query\MySQLQuery;
use Projom\Storage\SQL\Util\LogicalOperator;

// Result: ( Username IS NOT NULL ) OR ( Active = 0 AND Deleted = 0 )
$records = MySQLQuery::query('User')
           ->filterOn('Username', null, Operator::IS_NOT_NULL)
           ->filterOnFields([ 'Active' => 0, 'Deleted' => 0 ], logicalOperator: LogicalOperator::OR)
           ->select('*');
````
````
use Projom\Storage\Query\MySQLQuery;
use Projom\Storage\SQL\Util\Filter;
Use Projom\Storage\SQL\Util\Operator;
use Projom\Storage\SQL\Util\LogicalOperator;

$filterEQ = Filter::list(['Active' => 0, 'Deleted' => 0], logicalOperator: LogicalOperator::OR);
$filterNotNull = Filter::list(['Username' => null, 'Passoword' => null], Operator::IS_NOT_NULL);

// Result: ( ( Active = 0 OR Deleted = 0 ) OR ( Username IS NOT NULL AND Password IS NOT NULL ) )
$records = MySQLQuery::query('User')
           ->filterList($filterEQ)
           ->filterList($filterNotNull, logicalOperator::OR)
           ->select('*');
````
````
use Projom\Storage\Query\MySQLQuery;
use Projom\Storage\SQL\Util\Filter;
Use Projom\Storage\SQL\Util\Operator;
use Projom\Storage\SQL\Util\LogicalOperator;

$filterEQ = Filter::list(['Active' => 0, 'Deleted' => 0], logicalOperator: LogicalOperator::OR);
$filterNotNull = Filter::list(['Username' => null, 'Passoword' => null], Operator::IS_NOT_NULL);
$FilterList = Filter::combine(...$filterEQ, ...$filterNotNull);

// Result: ( Active = 0 OR Deleted = 0 AND Username IS NOT NULL AND Password IS NOT NULL )
$records = MySQLQuery::query('User')
              ->filterList($filterList)
              ->select('*');
````
## Insert records
````
use Projom\Storage\Query\MySQLQuery;
Use Projom\Storage\SQL\Util\Operator;

$users = [
    [ 'Username' => 'john.doe@example.com', 'Password' => 1234 ],
    [ 'Username' => 'jane.doe@example.com', 'Password' => 1234 ]
];

// Many records in a single statement.
$firstInsertedUserID = MySQLQuery::query('User')->insertMultiple($users);
````
````
use Projom\Storage\Query\MySQL;
Use Projom\Storage\SQL\Util\Operator;

$users = [
    [ 'Username' => 'john.doe@example.com', 'Password' => 1234 ],
    [ 'Username' => 'jane.doe@example.com', 'Password' => 1234 ]
];

// Multiple statements, allows for more work to be done.
$userIDs = [];
foreach ($users as $user)
    $userIDs[] = ->insert($user);

// More work.
MySQLQuery::query('User')->filterOn('UserID', $userIDs, Operator::IN)->select('*');
MySQLQuery::query('User')->filterOn('UserID', $userIDs, Operator::IN)->update([ 'Active' => -1 ]);
MySQLQuery::query('User')->filterOn('UserID', $userIDs, Operator::IN)->delete();
````
## Transactions
````
use Projom\Storage\Query\MySQLQuery;

// Example adding users with access.
try {
    MySQLQuery::startTransaction();

    $users = [ [ ... ], [ ... ], [ ... ], [ ... ] ];

    $userIDs = [];
    foreach ($users as $user)
        $userIDs[] = MySQLQuery::query('User')->insert($user);

    $userAccessRecords = [];
    foreach ($userIDs as $userID)
        $userAccessRecords[] = [ 'UserID' => $userID, 'Role' => Role::user ];

    MySQLQuery::query('UserAccess')->insert($userAccessRecords);
    MySQLQuery::endTransaction();
} catch (\Exception $e) {
    MySQLQuery::revertTransaction();
    // Handle exception however you want.
}
````
## Joins
````
use Projom\Storage\Query\MySQLQuery;
use Projom\Storage\SQL\Util\Join;

MySQLQuery::query('User')->joinOn('User.UserID', Join::INNER, 'UserAccess.UserID');
MySQLQuery::query('User')->joinOn('User.UserID = UserAccess.UserID', Join::INNER);

MySQLQuery::query('User')->joinOn('User.UserID', Join::INNER, 'UserAccess.UserID')->select('User.UserID', 'UserAccess.Role');
````
## Aggregate functions
````
use Projom\Storage\DB;

MySQLQuery::query('User')->select('COUNT(*)');
MySQLQuery::query('User')->select('Username', 'MAX(UserID)');
MySQLQuery::query('User')->select('UserID', 'MIN(CreatedAt)');
````
## Fetch
````
use Projom\Storage\Query\MySQLQuery;
Use Projom\Storage\SQL\Util\Operator;

MySQLQuery::query('User')->fetch('Username', 'John.doe@example.com');
MySQLQuery::query('User')->fetch('Firstname', [ 'Jane', 'John' ], Operator::IN);
````
## Your own sql
````
use Projom\Storage\Query\MySQLQuery;

$params = [ 'user_id' => 1 ];

$sql = 'SELECT User.Username, UserAccess.Role';
$sql .= ' FROM User';
$sql .= ' INNER JOIN UserAccess ON User.UserID = UserAccess.UserID';
$sql .= ' WHERE User.UserID = :user_id';

$records = MySQLQuery::sql($sql, $params);
````
````
use Projom\Storage\Query\MySQLQuery;

$sql = 'SELECT *';
$sql .= ' FROM User';

$records = MySQLQuery::sql($sql);
````