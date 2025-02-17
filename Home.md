# sad_spirit\pg_wrapper

> [!WARNING]
> These docs are outdated and are no longer maintained. The manual is now on [pg-wrapper.readthedocs.io](https://pg-wrapper.readthedocs.io/)

This package is not a DB abstraction layer even though it may look similar (and draw some inspiration from projects like [PEAR::MDB2](http://pear.php.net/package/MDB2) and [Doctrine::DBAL](http://www.doctrine-project.org/projects/dbal.html)). Its goal is to leverage PostgreSQL's strengths in PHP projects rather than assist with building RDBMS-agnostic applications.

One of such strengths is a [rich and extensible data type system](http://www.postgresql.org/docs/current/interactive/datatype.html), so pg_wrapper allows to
* Easily build string representations for query parameters,
* Automatically convert query result columns from string representations to native PHP types,
* Add custom converters for custom and ad-hoc types.

It also contains classes representing PostgreSQL's complex types (geometric, ranges, etc.)

## Basic usage

* [Connecting to a DB](connecting)
* [Executing a query](query)
* [Working with a query result](result)
* [Transactions handling](transactions)

## Main classes and interfaces

* [Connection class](Connection)
* [ResultSet class](ResultSet)
* [PreparedStatement class](PreparedStatement)<br /><br />
* [TypeConverter interface](TypeConverter)
  * [List of supported PostgreSQL types](types)  
* [TypeConverterFactory interface](TypeConverterFactory)
  * [DefaultTypeConverterFactory class](DefaultTypeConverterFactory)<br /><br />
* [Exception classes](exceptions)
