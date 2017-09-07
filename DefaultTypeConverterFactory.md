# `DefaultTypeConverterFactory` class

This is the default implementation of [`TypeConverterFactory` interface](TypeConverterFactory). Its instance is automatically added to a `Connection` unless `setTypeConverterFactory()` is explicitly used.

In addition to methods defined in the above interface, the following public methods are available:
* `registerConverter(string|callable|TypeConverter $converter, string|array $type, string $schema = 'pg_catalog')` - this registers a new converter for a base type. `$converter` argument is either a class name, a callable returning `TypeConverter` instance or an object implementing `TypeConverter` that will be used as a prototype for cloning.
* `setCompositeTypesCaching(bool $caching): $this` / `getCompositeTypesCaching(): bool` - this controls whether structure of composite (row) types will be stored in cache. If the cached list of columns is used to convert the composite value with different columns the conversion will obviously fail, so that should be set to false if 
  * composite types are used in application
  * changes to those types are expected

Note that it is only needed to register [converters for base types](types), proper converters for arrays / composites / ranges over these base types will be built automatically:
```PHP
$factory->registerConverter('BlahConverter', 'blah', 'blah');
$factory->getConverter('blah.blah[]');
```
will return
```PHP
new ArrayConverter(new BlahConverter());
```

## `getConverter()` arguments

`DefaultTypeConverterFactory::getConverter()` method accepts the following type specifications:
* Type [`oid`](https://www.postgresql.org/docs/current/static/datatype-oid.html) as integer, mostly needed for convering query results.
* Type name as a string. A minimal parser is implemented, so schema-qualified names like `'pg_catalog.int4'`, double-quoted identifiers like `'"CamelCaseType"'`, SQL standard names like `'CHARACTER VARYING'` will be understood.
* `TypeConverter` instance. Its properties will be updated from current `Connection` object if needed (e.g. date and time converters will use [`DateStyle` setting](https://www.postgresql.org/docs/current/static/runtime-config-client.html#RUNTIME-CONFIG-CLIENT-FORMAT) of connected database). 
* Composite type specification as an array `'column' => 'column type specification'`

There is a difference when requesting a converter by `oid` or by name:
* If no converter is found for a base type referenced by `oid`, an instance of `StubConverter` is returned. This means that an unknown type in query result will be left as string.
* If, however, no converter is found for a base type referenced by name, an `InvalidArgumentException` will be thrown. It is assumed that type names are provided manually, so there is an error on user's part (a typo in the name or converter was not registered).

## Caching

The class loads type metadata from database and can store it in the cache implementation set via `Connection::setMetadataCache()`.
It is higly recommended to use some sort of cache in production to prevent database lookups on each page request. Note though that
while the class is smart enough to reload metadata when `oid` is not found (i.e. a new type was added) it is unable to handle
changes in composite type structure, so either disable caching for that or invalidate cache manually.