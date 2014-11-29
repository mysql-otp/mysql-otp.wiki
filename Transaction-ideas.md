Mnesia style or exception passthru style
----------------------------------------

Both have the form `transaction(Fun)` but they have different semantics, pros and cons.

Mnesia style:

* Catches any exceptions and returns `{atomic, ResultOfFun}` or `{aborted, Reason}`.
* OTP style error handling.
* Stacktrace of the error is lost for `exit` and `throw` but not for `error`:
  * `error(foo)` --> `{aborted, {foo, Stacktrace}}`
  * `throw(foo)` --> `{aborted, {throw, foo}}`
  * `exit(foo)`  --> `{aborted, foo}`

Exception passthru style:

* Returns `ResultOfFun`.
* Doesn't (or doesn't appear to) catch errors, exits or throws. They can be caught outside the transaction with their full stacktrace intact. (This can be implemented with `try-catch` and `erlang:raise/3`.)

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