Mnesia style or exception passthru style
----------------------------------------

Both have the form `transaction(Fun)` but they have different semantics, pros and cons.

Mnesia style:

* Catches any exceptions and returns `{atomic, ResultOfFun}` or `{aborted, Reason}`.
* This is very much OTP style error handling.
* Stacktrace of the error is lost for `exit` and `throw` but not for `error`:
  * `error(foo)` --> `{aborted, {foo, Stacktrace}}`
  * `throw(foo)` --> `{aborted, {throw, foo}}`
  * `exit(foo)`  --> `{aborted, foo}`

Exception passthru style:

* Returns `ResultOfFun`.
* Doesn't (or doesn't appear to) catch errors, exits or throws. They can be caught outside the transaction with their full stacktrace intact. (This can be implemented with `try-catch` and `erlang:raise/3`.)
* Not OTP style.

Since MySQL/OTP aims to be OTP-ish, the Mnesia style is preferable. The passthru style can be simulated with Mnesia style ones. See below for an example.

Restartable transactions
------------------------

We can restart the transaction if a deadlock is detected.

This means that `Fun` can be called multiple times.

Mnesia has this and default number of retries is `inifinity`. It is possible and easy to detect deadlocks in MySQL. We only have to look at the error code returned by MySQL to see if it's a restartable error.

Nested transactions
-------------------

This can be implemented with savepoints. Make a savepoint for each nested transaction and keep track of them in a list.

Hos does restartable transactions work with nested transactions? Probably the entire outer-most transaction must be restarted.

With or without Pid
-------------------

Do we need the connection Pid as a parameter? Mnesia doesn't. How does that work? Mnesia has only one database and there is no connection. We need the pid.

Simulate passthru style with mnesia style transactions
------------------------------------------------------

It is possible for those who want it to implement their own wrapper transaction with close to the passthru semantics described above.

```Erlang
my_passthru_style_transaction(Fun) ->
    case transaction(Fun) of
        {atomic, ResultOfFun} ->
            ResultOfFun;
        {aborted, {throw, Throw}} ->
            %% Re-throw. The stacktrace is lost but who cares?
            throw(Throw);
        {aborted, {Reason, Stacktrace}} when is_list(Stacktrace) ->
            %% Re-raise the error with the same stacktrace so it appears
            %% like it was never caught.
            erlang:raise(error, Reason, Stacktrace);
        {aborted, Exit} ->
            %% Re-exit. The stacktrace is lost but who cares?
            exit(Exit)
    end.
```

It is not bomb proof but it works as long as nobody does things like `error(throw)`, `exit({throw, foo})` or `exit({badarg, [{erlang,integer_to_list,[foo],[]}, {lists,map,2,[{file,"lists.erl"},{line,1237}]}]}` it should work as expected, apart from the lost stacktrace in the throw and exit cases.