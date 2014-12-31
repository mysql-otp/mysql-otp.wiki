There is no single obvious way to represent date and time values in Erlang. The calendar types date() and time() are both triples of integers, thus indistinguishable in the general case (e.g. `{10,10,10}`). Also, time() and datetime() don't include microseconds and thus can not propertly represent all MySQL time and datetime values. We decided to go for OTP calendar types when possible.

The TIME type in MySQL needs some extra attention. It is actually used for two different things:

1. A point in time (within a day, any day, every day, etc.)
2. A duration

A point in time is always between 00:00:00 and 23:59:59.999999 while a duration can be negative or larger than 24 hours. A `calendar:time()` is always within the interval and does not include microseconds. We decided to represent TIME values in Erlang on the format as returned by `calendar:seconds_to_daystime/1`, namely `{Days, {Hours, Minutes, Seconds}}` where Days is any integer value, positive or negative. Note that in SQL "minus one second" is represented as `-00:00:01` while in "daystime format" it is represented as `{-1, {23, 59, 59}}`.

DATE is represented as `calendar:date()`, i.e. a triple of integers.

DATETIME and TIMESTAMP are represented as `calendar:datetime()`, i.e. `{{Year, Month, Day}, {Hours, Minutes, Seconds}}`.

Microseconds
------------

Microseconds are not used by default in MySQL and was not implemeted at all in the erly versions. They seem to have been added mostly for standard SQL conformance. From MySQL 5.6.4 it is possible to declare a DATETIME with microseconds one must write DATETIME(6) and for NOW() to return a DATETIME with microseconds, one must write NOW(6). Before 5.6.4 it was not possible to store TIME and DATETIMEs with microsecond precision.

Microseconds are also not included in the OTP calendar types. Therefore, we could consider microseconds a corner case that should not be a major factor for deciding on the representation.

We decided to replace the `Seconds` part in `calendar:time()` with a `float()` in the presence of microseconds. These values will look similar to the calendar ones but calendar functions will probably not work on them.

MySQL | Erlang
------|---------
DATE  | `calendar:date()`
DATETIME without microseconds | `calendar:datetime()`
DATETIME with microseconds | `{calendar:date(), {0..23, 0..59, float()}}`
TIME without microseconds | `{Days :: integer(), calendar:time()}`
TIME with microseconds | `{Days :: integer(), {0..23, 0..59, float()}}`

Migrating from Emysql
---------------------

In Emysql DATE, TIME and DATETIME values are represented as `{date, calendar:date()}`, `{time, calendar:time()}`, `{datetime, calendar:datetime()}` respectivtely. Microseconds are not possible and neither is negative TIME values.

As input, terms on the form `{integer(), integer(), integer()}` are also possible for DATE and TIME values. They are sent in text form and MySQL interprets the values as DATE or a TIME depending on the context. (DATE and TIME values are sent as strings on the form `YYMMDD` or equivallently `HHMMSS` which MySQL interprets correctly for columns of the types DATE and TIME. If used in a DATETIME context, it is interpreted as a date.)

Time zones
----------

MySQL/OTP does not attempt to convert any date or time value with regard to time zones. Here is an introduction to what needs to be considered if you need to do that.

In MySQL, TIMESTAMP values are stored in UTC and converted to and from the local timezone when the values are fetched and stored. DATETIME, DATE and TIME values are stored without timezone information. For these you typically have to assume that they are stored in the server's current time zone and the server time zone never changes (apart from summer time aka daylight saving time).

To determine which time zone MySQL regards as the current time zone, the MySQL variables `@@time_zone` is either a named time zone but most often it is `SYSTEM` which indicates that the current timezone is the "system timezone". The system time zone is given by the `@@system_time_zone` variable. In my case, I get `CET` as the system time zone.

Can we assume all datetime values we get from MySQL are in the current timezone? Well, not really. For TIMESTAMPs that should be fine, but for a DATETIME, if it is stored during the summer and fetched during the winter or vice-versa, the offset from UTC is actually not the same as for the current offset from UTC (if summer time aka daylight saving time is used for the timezone in question).

A way to avoid time zone problems is to set the time zone to UTC and store all date and time values in UTC. This can be done by executing the query `SET time_zone = '+00:00'` each time you connect to MySQL. This requires that you don't already have any non-UTC date and time values stored.