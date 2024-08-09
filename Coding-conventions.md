
## Creating objects

Objects implements a static ``::create`` method and takes same arguments as the constructor.<br>

If the object is a simpler DTO-like object the new keyword can be used.

### Examples
````
$customType = CustomType::create($args);
$customDTO = new CustomDTO($args);
````
## Types

Ordering of types in a union, from left to right.
1. null
2. string
3. int
4. float
5. array
6. object / custom type

If the method can return any type, the keyword ``mixed`` can be used.

### Examples
````
public function method(): null|string|int|float|array|object {}
public function method(): mixed {}
public function method(null|string|int $args): null|array|CustomType {}
````

Nullable return types are achieved by using union typing.

## Arrays and objects

If some data can be identified as an entity, usually meaning it can be recognized by an id or other unique identifier.<br>
This data should be represented as an object. A common example is a User.<br>

For simpler data, not uniquely identified, arrays should be used.

### Array structures
If theres one or two elements in the array, they should be written on the same line.<br>
If any of the elements is an array it should be on a new line.<br>
Each new array level should be indent be either four spaces or one tab.<br>
No white spaces between the elements and brackets.
````
$array = ['key' => 'value', 'key2' => 'value2'];

$array = [
    'key' => 'value', 
    'key2' => 'value2',
    'key3' => 'value3'
];

$array = [
    'key' => 'value',
    'array' => ['key' => 'value', 'key2' => 'value2']
];

$array = [
    'key' => 'value',
    'array' => [
        'key' => 'value', 
        'key2' => 'value2',
        'key3' => 'value3'
    ]
];
````

## Method arguments

A method may have up to three arguments. If its necessary, this can be stretched to four.<br>
If theres a need to have more than 3-4 arguments consider using an array or DTO, depending on the context.

### Examples
````

````
