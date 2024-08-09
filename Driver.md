## MySQL / MariaDB

The default data store access is achieved through PDO-object.<br>

## Configuration

The current supported structure for a driver configuration.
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

The idea and purpose of the ``$options`` array is to offer a way to dynamically initiate the driver with certain behaviour.<br>
At the moment it supports loading the mysql driver default PDO-object with chosen attributes.
````
$options = [
    'ATTR_DEFAULT_FETCH_MODE' => 'FETCH_ASSOC'
];
````
