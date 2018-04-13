(Viktor Söderqvist, 1 Dec 2014)

There are several MySQL drivers already in Erlang. One could argue that we should contribute to one of
the existing ones of which [Emysql](/Eonblast/Emysql/) is the most widely used. I (Viktor) have
contributed to Emysql in the past in order to improve it, but it has some problems that are hard to fix while keeping backward compatibility.

1. No clear separation between connection pool, socket communication and protocol code. Because of this,
   Emysql (as of 2014-12-14) still doesn't have transactions.
2. Emysql only implements half of the protocol (the "text protocol") for plain queries and avoids the
   other half (the "binary protocol") which should be used for prepared statements.
3. The API could be better...

See [[Comparison of MySQL clients]] for a side-by-side comparison of features.

We started playing with the idea of creating a new driver (AKA client library) from scratch. More ideas
came up on what we wanted to change in Emysql and I (Viktor) started to implement them. As the name
MySQL/OTP suggests we wanted to make it more "OTP-ish". These are some of the main differences from
Emysql:

* Don't use records in the public API.
* Use a proper gen_server for a connection.
* Don't include a connection pool. Poolboy is a general purpose worker pool factory which does this job
  very well. For instance, it is commonly used with the PostgreSQL driver. For those who don't need a
  connection pool, it is enough to add a MySQL connection to a standard OTP supervision tree.
* Revised Erlang term representation for SQL values which whould not possible to change in Emysql without
  breaking backward compatibility, some of which have appeared in MySQL 5.0 or later.
