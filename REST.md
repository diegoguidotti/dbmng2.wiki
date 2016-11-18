# HOW TO EXECUTE REST

The easiest way to execute the rest for all the table of the dbmng_tables
```php
    $app = new App($DB, array('user' => ..., 'aParamDefault' => array('dbname' => ...)));

    $h = new DbmngHelper($app);
    $h->exeAllRest( $router );
```

Another way to execute the rest is the following one
```php
    $app = new App($DB, array('user' => ..., 'aParamDefault' => array('dbname' => ...)));

    $h   = new DbmngHelper($app);
    $aForm = $h->getFormArrayById($id_table);
    $dbmng = new Dbmng($app, $aForm['aForm'], $aParam);
    $api = new Api($dbmng);
    $api->exeRest($router);
```

IMPORTANT: if you define an alias for a particular table you must use the alias for to call the API

# aParam
* **tbl_order**: the sql string containing the ordr by statement (es. "field1. field2 desc")
* **filters**: associative array containing the field (as a key) and the required value (as a value); it filters select, update, delete and insert (does not allow to perform operation using different values then the filtered one)
* **table_extension**: array to extend the data of the select with custom data
  *sql* the query to extend the data
  *field_name* the name of the field in the resulting data (default more_data)
* **access** the method  if the user roles allow each type of method

'access' is a variable in aParam that can be configured to grant the roles for each methods (select, insert, update and delete):

```php
    {  'access': {    'select': ['*'], // all the role can execute the select
                      'insert': ['registered user'], // all registered user can execute insert   
                      'update': ['registered user'], // all registered user can execute update   
                      'delete': ['administrator']  // administrator user can execute delete
                  }
    }
```
It is possible to define for each method (select, insert, update and delete) different roles:
* administrator
* registered user
* * (all the roles)