MySQL/OTP project wiki
======================

Why another MySQL driver?
-------------------------

There are several MySQL drivers already in Erlang. One could argue that we should contribute to one of
the existing ones of which [Emysql](/Eonblast/Emysql/) is the most widely used. I (Viktor) have
contributed to Emysql in order to improve it, but it has some serious flaws that are not possible to fix
without changing the API and thus breaking backward compatibility:

* First of all, Emysql is tightly coupled with a built-in connection pool. When executing a sequence of
  queries, each of them typically executes on a different connection. As a user, it is virtually
  impossible to checkout a connection from the connection pool, make a sequence of queries over the
  connection and then safely return it to the pool. This makes it very hard to implement transactions. As
  of today, Emysql doesn't have transactions, which is arguably poor for a driver toward a transactional
  RDBMS like MySQL.
* Further, Emysql only implements the so-called "text protocol" for plain queries and avoids the "binary
  protocol" for prepared statements with a workaround where session variables on the server are set and
  the prepared statement is executed with `EXECUTE` SQL code in a plain query.
* Finally, the source code of Emysql is messy. It doesn't have a clear separation of connection pool,
  connection, socket communication and the protocol itself. Processes are spawned and monitored in an
  ad-hoc fashion instead of rock-solid gen_servers and supervision trees.

We started playing with the idea of creating a new driver (AKA client library) from scratch. More ideas
came up on what we wanted to change in Emysql and I (Viktor) started to implement them. As the name
MySQL/OTP suggests we wanted to make it more "OTP-ish". These are some of the main differences from
Emysql:

* Don't use records in the public API.
* Use a proper gen_server for a connection.
* Don't include a connection pool. Poolboy is a general purpose worker pool factory which does this job
  very well. For instance, it is commonly used with the PostgreSQL driver. For those who don't need a
  connection pool, it is enough to add a MySQL connection to a standard OTP supervision tree.

About the authors
-----------------

This project was initiated by Emil "Emfa" ([emfa](https://github.com/emfa/)), Raoul ([RaoH](https://github.com/RaoH/)) and Viktor ([zuiderkwast](https://github.com/zuiderkwast/)). We work for Textalk AB where we're using Erlang and MySQL in an e-commerce platform. Most of the code so far, as well as this introduction, have been written by Viktor.

Mission
-------

We decided to make this a project separate from the company where we work and to make it a project with
the sole purpose to provide a good MySQL driver to the free-software community. We are doing this in
our spare time but we hope to be able to spend some office time on it in the future.

We welcome everyone interested in a new MySQL client for Erlang to post bug reports and suggestions using the issue tracker or this wiki and to contribute code by pull requests. Active contributors will be added as owners of this github "organisation". Important decisions are made by these owners.

Internal design
---------------

Modules:

* mysql: public API
* mysql_connection: gen_server, socket communication
* mysql_protocol: parse packets, build packets, encode and decode values...