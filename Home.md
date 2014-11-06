MySQL/OTP project wiki
======================

About the project
-----------------

This project is initiated by [emfa](https://github.com/emfa/), [RaoH](https://github.com/RaoH/) and [zuiderkwast](https://github.com/zuiderkwast/). We're using Erlang and MySQL in a proprietary project where we currently are using [Emysql](/Eonblast/Emysql/) with a few patches but have some problems with it and we think that the community lacks a good driver.

We decided to make this a project separate from the company where we work (Textalk) and to make it a project with the sole purpose to provide an good MySQL driver to the free software community. We are doing this in our spare time but we hope to be able to spend some office time on it in the future.

We welcome everyone interested in a new MySQL driver for Erlang to post bug reports and suggestions using the issue tracker or this wiki and to contribute code by pull requests. Active contributors will be added as owners of this github "organisation". Important decisions are made by these owners.

TODO
----

Just adding some tasks here while i'm at it. We could use the issue tracker for this.

- [ ] Decide the public API
- [ ] Implement stuff
  - [x] Implement socket communication
  - [x] Implement handshake
  - [x] Implement the text protocol (for ordinary queries)
  - [ ] Implement the binary protocol (for prepared statements)
- [ ] Set up Travis
- [ ] Documentation
  - [ ] Simple example
  - [ ] Example on use with poolboy

API suggestion
--------------

The module `mysql` for the public API. Nobody would use another mysql driver in the same project so the name clash with the old driver shouldn't be a problem, should it?

```Erlang
Opts = [{host, "localhost"}, {user, "foo"}, {password, "hello"},
        {database, "test"}],

%% This will maybe be renamed to start_link/1
{ok, Pid} = mysql:connect(Opts),

%% A query returning results
{ok, ColumNames, Rows} = mysql:query(Pid, <<"SELECT * FROM mytable">>),

%% An "anonymous prepared statement" with parameters, prepared and executed
%% on the fly
{ok, ColumnNames, Rows} =
    mysql:query(Pid, <<"SELECT * FROM mytable WHERE id=?">>, [42]),

%% A query not returning any rows just returns ok.
ok = mysql:query(Pid, "INSERT INTO mytable (foo, bar) VALUES (?, ?)",
                 [1, 42]),

%% Separate calls to fetch more info about the last query
LastInsertId = mysql:insert_id(Pid),
AffectedRows = mysql:affected_rows(Pid),
WarningCount = mysql:warning_count(Pid),

%% Named prepared statements
{ok, foo} = mysql:prepare(Pid, "SELECT * FROM mytable WHERE id=?", foo),
{ok, Columns, Rows} = mysql:execute(Pid, foo, [42]),

%% Unnamed prepared statements
{ok, StmtId} = mysql:prepare(Pid, "SELECT * FROM mytable WHERE id=?"),
{ok, Columns, Rows} = mysql:execute(Pid, StmtId, [42]).

%% Transactions: If an exception (throw/error/exit) occurs, the transaction
%% is rollbacked without catching the exception. This means transactions are
%% transparent to error handling.
try
    mysql:transaction(
        Pid,
        fun () ->
            ok = mysql:query(Pid, "INSERT INTO mytable (foo) VALUES (1)"),
            throw(foo),
            ok = mysql:query(Pid, "INSERT INTO mytable (foo) VALUES (1)")
        end
    )
catch
    throw:foo ->
        %% Foo occurred. Fortunately nothing was stored.
        foo_occured
end.
```

Code structure suggestion
-------------------------

Modules:

* mysql: public API
* mysql_connection: gen_server
* mysql_protocol: parse packets, build packets