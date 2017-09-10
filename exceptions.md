# Exception classes

The package contains base exception interface `\sad_spirit\pg_wrapper\Exception` and several specialized exception classes that extend [SPL Exception classes](http://php.net/manual/en/spl.exceptions.php) and implement this interface. Therefore all exceptions thrown in `pg_wrapper` can be caught with
```PHP
try {
    // Do some database-related stuff
} catch (\sad_spirit\pg_wrapper\Exception $e) {
    // Handle exception
}
```

All exception classes belong to `sad_spirit\pg_wrapper\exceptions` namespace:

* `RuntimeException extends \RuntimeException` - Namespaced version of SPL's RuntimeException.
  * `ConnectionException extends RuntimeException` - Thrown when database connection fails.
* `InvalidArgumentException extends \InvalidArgumentException` - Namespaced version of SPL's InvalidArgumentException.
* `InvalidQueryException extends \UnexpectedValueException` - Exception thrown on failed query. The class defines `getSqlState()` method returning [SQLSTATE error code](https://www.postgresql.org/docs/current/static/errcodes-appendix.html) if one is available.
* `TypeConversionException extends \DomainException` - Exception thrown when conversion of value from/to database representation fails.
