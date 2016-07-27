HOW TO EXECUTE REST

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