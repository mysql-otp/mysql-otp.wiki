What the heck is this?

A parametrized query is implemented using prepared statements. This is a parametrized query:

```Erlang
1> mysql:query(Pid, "SELECT * FROM foo WHERE id=?", [Id]).
{ok,[<<"id">>,<<"bar">>],[[1,<<"baz">>],[2,<<"bah">>]]}
```

In SQL, you need to call "CREATE STATEMENT" to create the prepared statement before you can execute using it using "EXECUTE" and passing values for the `?` place holders. This is two calls. When you are done you need to delete the prepared statement using "DROP STATEMENT".

The MySQL/OPT is saving the prepared statement so when the same query is used again within a certain time (the cache TTL) the same prepared statement can be used. The query itself is used as a key.