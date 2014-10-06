# Executing a query

## Specifying parameter types

## Specifying result column types

Generally you don't need to specify types for columns in query result: these are deduced from DB metadata.

One notable exception is a column defined by a row type constructor:
```PHP
$composite = $conn->execute("select ROW('fuzzy dice', 42, 1.99) as needstype");
var_dump($composite[0]['needstype']);
```
the above will output
```
string(22) "("fuzzy dice",42,1.99)"
```
To provide necessary type information for a `ResultSet` you can either pass it to `execute()` / `executeParams()`:
```PHP
$composite = $conn->execute(
    "select ROW('fuzzy dice', 42, 1.99) as needstype"
    array(array('text', 'int4', 'float8'))
);
var_dump($composite[0]['needstype']);
```
or call `setType()` on the `ResultSet` instance:
```PHP
$composite = $conn->execute("select ROW('fuzzy dice', 42, 1.99) as needstype");
$composite->setType('needstype', array('text', 'int4', 'float8'));
var_dump($composite[0]['needstype']);
```
both of the above will output
```
array(3) {
  [0] =>
  string(10) "fuzzy dice" 
  [1] =>
  int(42)
  [2] =>
  double(1.99)
}
```