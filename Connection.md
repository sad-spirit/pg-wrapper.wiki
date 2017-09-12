# `Connection` class

This is the main class, wrapping around pgsql connection resource and providing methods to run queries on it.

Constructor `__construct(string $connectionString, bool $lazy = true)` accepts a string suitable for [`pg_connect()`](http://www.php.net/manual-lookup.php?pattern=pg_connect). The second parameter `$lazy` controls whether to open the connection immediately (`$lazy = false`) or postpone connecting until needed (`$lazy = true`, the default).

## Connection related methods

* `connect(): $this` - Explicitly [connects to the database](connecting). The method will be called implicitly if the connection is needed. Throws `ConnectionException` if connecting fails.
* `disconnect(): $this` - Disconnects from the database.
* `isConnected(): bool` - Checks whether the connection was made.
* `getResource(): resource` - Returns database connection resource. Will call `connect()` if not connected yet.
* `getConnectionId(): string` - Returns a unique identifier for connection. The identifier is based on connection string and is used by `DefaultTypeConverterFactory` as cache key prefix for connection-related data. May be used for cache invalidation as well.

## Type conversion related methods

* `getTypeConverterFactory(): TypeConverterFactory` - Returns [the factory object](TypeConverterFactory) for converters to and from PostreSQL representation. If one was not set explicitly, creates and sets an instance of [`DefaultTypeConverterFactory`](DefaultTypeConverterFactory).
* `setTypeConverterFactory(TypeConverterFactory $factory): $this` - Sets the factory object for converters to and from PostgreSQL types.
* `getTypeConverter(mixed $type): TypeConverter` - Returns [type converter](TypeConverter) for the given [database type](types). This is a shorthand for `$this->getTypeConverterFactory()->getConverter($type)` and accepts the same parameters as the latter.
* `guessOutputFormat(mixed $value): null|string` - Tries to guess an output converter for PHP variable (based on type) and return its native string representation. Will throw `TypeConversionException` if unable to guess.
* `quote(mixed $value, mixed $type = null): string` - Quotes a value for inclusion in query, taking connection encoding into account. This is only needed when building a query by hand, `$sql .= 'WHERE foo = ' . $connection->quote($foo);`
  That way of building queries is not recommended, use any of the methods that allow passing parameters separately from query.

## Query execution methods

An [overview of query execution](query) details the benefits/drawbacks of these methods. All of the methods throw an `InvalidQueryException` if execution fails.

* `execute(string $sql, array $resultTypes = array()): ResultSet|int` - Executes a given query. For queries that return rows this method returns a [`ResultSet` object](ResultSet), for data modification queries it returns the number of affected rows. `$resultTypes` information is passed to `ResultSet` and overrides automatically determined types.
* `executeParams(string $sql, array $params, array $paramTypes = array(), array $resultTypes = array()): ResultSet|int` - Executes a given query with the ability to pass parameters separately. The query should contain positional placeholders `$1`, `$2`, … that will be replaced by `$params` on execution. `$paramTypes` specify the types for query parameters, `$resultTypes` information will be passed to `ResultSet`.
* `prepare(string $query, array $paramTypes = array()): PreparedStatement` - Prepares the given query for execution, returning a [`PreparedStatement` object](PreparedStatement). As above, the query should contain positional placeholders, `$paramTypes` specify types for them.


## Transaction related methods

A [non-trivial usage example](transactions) is available.  

* `beginTransaction(string $savepoint = null): $this` - Starts a transaction or sets a savepoint. Throws a `RuntimeException` if trying to create a savepoint outside the transaction block.
* `commit(string $savepoint = null): $this` - Commits a transaction or releases a savepoint. Throws a `RuntimeException` if trying to release a savepoint outside the transaction block. Calling `commit()` and `rollback()` without an argument is a no-op if a transaction was not started.
* `rollback(string $savepoint = null): $this` - Rolls back changes done during a transaction or since a specific savepoint. Throws a `RuntimeException` if trying to roll back to a savepoint outside the transaction block.
* `inTransaction(): bool` - Checks whether a transaction is currently open.


## Cache related methods

* `setMetadataCache(CacheItemPoolInterface $cache): $this` - Sets the DB metadata cache
* `getMetadataCache(): CacheItemPoolInterface` - Returns the DB metadata cache

`CacheItemPoolInterface` is defined in [PSR-6](http://www.php-fig.org/psr/psr-6/) so use any compatible implementation. Currently this cache is used by `DefaultTypeConverterFactory` to store type information loaded from database. It is higly recommended to use the cache in production to prevent database metadata lookups on each page request.
