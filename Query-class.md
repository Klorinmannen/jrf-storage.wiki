## Definition

### Fetch
Returns a set of all matching records.
````
public function fetch(string $field, mixed $value, Operator $operator = Operator::EQ): array
````

### Select
Returns a set of all matching records.<br>
The input is either a comma seperated list of fields or an array with fields as values.
````
public function select(string ...$fields): array
public function get(string ...$fields): array // Alias method for select
````

### Update
Returns the number of affected rows.<br>
The input is a 1-dimensional array of key-value pairs.<br>
Example: `[ 'Username' => null, 'Password' => null ]`
````
public function update(array $fieldsWithValues): int
public function modify(array $fieldsWithValues): int // Alias method for update
````

### Insert
Returns the primary id of the inserted row.<br>
The input array is 2-dimensional. Representing list of records to be inserted.<br>
Example: `[ [ 'Username' => ' john@... ' ], [ 'Username' => 'jane@...' ], [ ... ] ]`
````
public function insert(array $fieldsWithValues): int
public function add(array $fieldsWithValues): int // Alias method for insert
````

### Delete
Returns the number of affected rows.<br>
Caution: Make sure to add a filter before calling this as it will delete everything not filtered out.
````
public function delete(): int
public function remove(): int // Alias method for delete
````

### Join
Example: `DB::query('User')->joinOn('User.UserID', Join::LEFT, 'UserAccess.UserID');`<br>
Result: "LEFT JOIN \`UserAccess\` ON \`User\`.\`UserID\` = \`UserAccess\`.\`UserID\"
````
public function joinOn(
    string $currentCollectionWithField, 
    Join $join, 
    string|null $onCollectionWithField = null
): Query
````

### Filter
The first argument is a key-value pair list of fields and corresponding value(s) to filter on.<br>
Example: `[ 'UserID' => [13, 23, 213 ] ]`

The logical operator chosen is used to combine this filter with the next coming filter.

Grouping filters allows for constructing of more complex filters.

Tip: Make use of named arguments.<br>
Example: `DB::query('User')->filterOn([ ... ], logicalOperator: LogicalOperator::OR)->filterOn([ ... ], Operator::NOT_NULL);`
````
public function filterOn(
    array $fieldsWithValues,
    Operator $operator = Operator::EQ,
    LogicalOperator $logicalOperator = LogicalOperator::AND,
    bool $groupFilter = false
): Query
````

### Group
````
public function groupOn(string ...$fields): Query
````

### Sort
````
public function sortOn(array $sortFields): Query
````

### Limit
````
public function limit(int|string $limit): Query
````