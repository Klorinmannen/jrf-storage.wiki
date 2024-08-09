
## Creating objects

Objects implements a static ``::create`` method and takes same arguments as the constructor.<br>

If the object is a simpler DTO-like object the new keyword can be used as these usually have public readonly members.

#### Examples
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

#### Examples
````
public function methodA(): null|string|int|float|array|object {}
public function methodB(): mixed {}
public function methodC(null|string|int $args): null|array|CustomType {}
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
No white spaces between the elements and brackets.<br>
Array unpacking and variadics are encouraged.

#### Examples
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

// Merge two or more arrays
$array = [...$array1, ...$array2];

// Unpack
[$to, $cc, $bcc] = $recipients;

foreach ($recipients as [$to, $cc, $bcc]) { ... }
````

## Methods

### Arguments
A method may have up to three arguments. If its necessary, this can be stretched to four.<br>
Depending on the context, if theres a need to have more than 3-4 arguments consider using an array or DTO.<br>

Never create an array directly as an argument.<br>

#### Examples
````
// Ok
public function methodA(int $r, int $g, int $b, int $a): string

// Not ok, consider using an array to transfer a list of users.
public function methodB(User $userA, User $userB, User $userC, User $userD): string

// List of users.
public function methodB(array $userList): string

// Not ok
public function methodC(['key' => 'value']): string

// Better
$array = ['key' => 'value'];
public function methodC($array): string

// Ok
[$to, $cc, $bcc] = static::sortRecipients($recipients);
````
### Return value

Try to capture the return value as the variable mentioned by the methods name.<br>
Try not to put a method call on the return statement.

#### Examples
````
// Ok
public function createUser(string $username, string $password): User
{
    // Do some work to create a user.
    $user = userService::createUser( ... );

    return $user;
}

// I wont hang anyone, but...
public function createUser(string $username, string $password): User
{
    // Do some work to create a user.
    return userService::createUser( ... );
}
````
