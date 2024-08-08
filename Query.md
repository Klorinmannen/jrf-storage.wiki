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