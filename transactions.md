# Transactions

`Connection` class has the following convenience methods for transaction handling: `beginTransaction()`, `commit()`, `rollback()`, and `inTransaction()`.

`beginTransaction()`, `commit()`, and `rollback()` accept an optional `$savepoint` parameter: 
* when omitted they execute `BEGIN`, `COMMIT`, and `ROLLBACK` queries, 
* when provided they execute `SAVEPOINT`, `RELEASE SAVEPOINT`, and `ROLLBACK TO SAVEPOINT` with the given savepoint name.

`inTransaction()` checks whether there is a transaction open.

[Using savepoints to perform an `UPSERT`](https://www.postgresql.org/docs/current/static/plpgsql-control-structures.html#PLPGSQL-UPSERT-EXAMPLE):
```PHP
$connection->beginTransaction();
while (true) {
    $result = $connection->executeParams(
        'update data set name = $2 where id = $1 returning id',
        array($id, $name)
    );
    if (0 < count($result)) {
        return $result[0]['id'];
    }

    $connection->beginTransaction('try_insert');

    try {
        $result = $connection->executeParams(
            'insert into data (id, name) values ($1, $2) returning id',
            array($id, $name)
        );
        $this->connection->commit('try_insert');
        return $result[0]['id'];

    } catch (InvalidQueryException $e) {
        if ('23505' === $e->getSqlState()) { // code for unique_violation
            $connection->rollback('try_insert');
        } else {
            $connection->rollback();
            throw $e;
        }
    }
}
$connection->commit();

```