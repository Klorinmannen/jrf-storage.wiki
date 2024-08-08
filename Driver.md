## Configuration

The current supported structure for a driver configuration.<br>

The $options array is meant to be a way to dynamicaly initiate the driver with a certain behaviour.<br>
For example the mysql driver PDO can be created with attributes using $options.

````
$config = [
    'driver' => 'mysql',
    'username' => 'username',
    'password' => 'password',
    'host' => 'host',
    'port' => 'port',
    'database' => 'database',
    'charset' => 'charset',
    'collation' => 'collation',
    'options' => []
];
````