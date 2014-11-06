This page aims at comparing and describing some different MySQL clients/drivers for Erlang.

TODO: Add a comparison overview table of the clients here.
MySQL/OTP
---------

New project implementing the 4.1+ protocol from scratch, aiming to be better than the exising clients.

* Binary protocol: yes
* Connection pool: external
* Records in public API: no
* Started: 2014
* Latest version: (none)
* Tests: 80-90% code coverage
* Website: https://github.com/mysql-otp/mysql-otp/

ErlMySQL
--------

This client by Alexei Krasnopolski is said to be modelled after MySQL Connector/C, the main C client library. It has implemented many features such as the binary protocol for prepared statements.

Architecture: An application supervises multiple connection pools. Each connection pool manages connections. A connection is a gen_server. The library contains multiple unprefixed modules with general names such as "connection" and "helper_common".

Interface: Multiple modules are used in the public interface, notably "my" (to create a connection pool which he calls "datasource"), "datasource" (to get a connection) and "connection" (to execute queries, etc.). Records are used at all levels.

* Erlang native
* Binary protocol: yes
* Records in public API: yes
* Website: http://erlmysql.sourceforge.net/
* Source code: http://sourceforge.net/p/erlmysql/code/HEAD/tree/source/trunk/
* Appeared: 2010
* Latest version: 1.2.4 (2014)
* License: Apache 2

Emysql
------

Emysql is a rewrite of the older erlang-mysql-driver. It works with Erlang/OTP 7.1 with warnings for deprecated types.

Architecture: The application supervises a "connection manager" which is a gen_server that manages multiple connection pools. A connection is not a process but just a record in the state of the connection manager. When a query is executed, a process is spawned to execute the query and error handling is done by monitoring this process. Instead of a timeout on the recv calls from the socket, the process is killed after a certain time if a query takes too long to execute, whereafter a new connection is opened and returned to the connection pool. This design makes error handling very messy and transactions not feasible to implement. Therefore, Emysql still lacks transaction support.

* Binary protocol: no
* Transactions: no
* Connection pool: builtin
* Records in public API: yes
* Last version: 0.4.1 (2014)
* Tests: some

erlang-mysql-driver
-------------------

There are multiple versions of this historic driver. It probably shares much of the design with Emysql and thus many of Emysql's problems.

The queries are executed in the caller's process. The process dictionary of caller's process is used for things such as transaction state. There is transaction handling but it is not bomb-proof. (Exceptions such as `throw(foo)` that doesn't always cause the transaction to rollback.)

* Binary protocol: no
* Transactions: yes
* Connection pool: builtin
* Records in public API: yes
* Website: https://code.google.com/p/erlang-mysql-driver/
* Last updated: 2007
* License: BSD 3-Clause

Description:

> This MySQL driver for Erlang is based on the Yxa driver obtained from Process One (at https://support.process-one.net/doc/display/CONTRIBS/Yxa). It includes several new features such as prepared statements, transactions, binary queries, type-converted query results, more efficient logging and a new connection pooling mechanism.

mysqlerl
--------

This is a port driver which means it is using one OS process per connection.

"ODBC compatible MySQL Erlang port driver, using libmysqlclient."

* Website: https://github.com/bjc/mysqlerl