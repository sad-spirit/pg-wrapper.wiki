# `TypeConverterFactory` interface

Classes that create type converters implement this interface.

It defines two methods:
* `getConverter(mixed $type): TypeConverter` - returns a type converter for the given type specification
* `setConnection(Connection $connection): $this` - sets database connection info, to be able to load metadata for a particular database

Type specification format for `getConverter()` is not fixed, but any `Factory` should accept at least type `oid` as returned by
[`pg_field_type_oid`](http://www.php.net/manual-lookup.php?pattern=pg_field_type_oid) function, since this is what `ResultSet`
passes. Note that we don't use textual type description returned by [`pg_field_type`](http://www.php.net/manual-lookup.php?pattern=pg_field_type) 
for the following reasons:
* Schema information is not returned
* Internally `pg_field_type` just loads the whole `pg_catalog.pg_type` data into memory on the first call and later
  searches it for type `oid`. We do the same in `DefaultTypeConverterFactory`, but load more info and allow caching of the resultant array.

## Implementations

The package contains two implementations of `TypeConverterFactory`: [`converters\DefaultTypeConverterFactory`](DefaultTypeConverterFactory) and
`converters\StubTypeConverterFactory`. `getConverter()` method of the latter will return
* `$type`, if it is an instance of `TypeConverter`. It will be configured with current `Connection` if it implements `ConnectionAware`.  
* An instance of `converters\StubConverter` if `$type` is anything else. 

This can be used to essentially disable type conversion, making package behave like stock `pgsql` extension.
