There is no single obvious way to represent date and time values in Erlang. The calendar types date() and time() are both triples of integers, thus indistinguishable in the general case (e.g. `{10,10,10}`). Also, time() and datetime() don't include microseconds and thus can not propertly represent all MySQL time and datetime values.

The TIME type
-------------

The TIME type in MySQL needs some extra attention. It is actually used for two different things:

1. A point in time (within a day, any day, every day, etc.)
2. A duration

A point in time is always between 00:00:00 and 23:59:59.999999 while a duration can be outside this interval. A `calendar:time()` is always within the interval and does not include microseconds.

Microseconds
------------

Microseconds are not used by default in MySQL and was not implemeted at all in the erly versions. They seem to have been added mostly for standard SQL conformance. From MySQL 5.6.4 it is possible to declare a DATETIME with microseconds one must write DATETIME(6) and for NOW() to return a DATETIME with microseconds, one must write NOW(6). Before 5.6.4 it was not possible to store TIME and DATETIMEs with microsecond precision.

Microseconds are also not included in the OTP calendar types. Therefore, we could consider microseconds a corner case that should not be a major factor for deciding on the representation.

Possible Erlang representations of date and time values
-------------------------------------------------------

* mostly OTP calendar types
* Emysql style
* epgsql style
* erlang:timestamp() aka "now()"

If we want more than one representation, we could add an option such as `{datetime, emysql | epgsql | now | ...}`.

OTP calendar + other
--------------------

OTP calendar types when possible and when unambigous.

MySQL | Erlang
------|---------
DATE  | `calendar:date()`
DATETIME without microseconds | `calendar:datetime()`
DATETIME with microseconds | `{calendar:date(), {0..23, 0..59, float()}}`
TIME without microseconds | `{Days :: integer(), calendar:time()}`
TIME with microseconds | `{Days :: integer(), {0..23, 0..59, float()}}`

One possibility for TIME is `{Days :: integer(), calendar:time()}`. This is used by `calendar:seconds_to_daystime()` and can represent TIME values outside the interval [00:00:00, 23:59:59] though it still doesn't represent microseconds.

The idea is to replace the seconds part with a float() in the presence of microseconds. These values will look similar to the calendar ones but calendar functions will probably not work on them.

Emysql style
------------

`{date, calendar:date()}`, `{time, calendar:time()}`, `{datetime, calendar:datetime()}`

Microseconds: no

Negative TIME values: no

Also accepts terms on the form `{integer(), integer(), integer()}` for DATE and TIME values.

TIME and DATE values are sent as a string on the form `YYMMDD` or equivallent `HHMMSS` and implicitly converted by MySQL to the type required by the context. If used in a DATETIME context, it will be interpreted as a date. Example:

```
mysql> SELECT '101112' + INTERVAL 1 HOUR;
+----------------------------+
| '101112' + INTERVAL 1 HOUR |
+----------------------------+
| 2010-11-12 01:00:00        |
+----------------------------+
1 row in set (0,00 sec)
```

Epgsql
------

TODO

All date and time types as erlang:timestamp()
---------------------------------------------

* Can represent microseconds
* Independent of time zone
* Can't represent negative TIME values
* One Erlang type for all different MySQL date and time types

Since erlang:now() is a unix timestamp, i.e. the number of seconds since the epoch in UTC, we need to convert timestamps between the MySQL server's timezone and UTC.

Because DATETIME, DATE and TIME are stored without timezone information, we have to assume they are stored in the server's current time zone, i.e. the server time zone never changes (apart from summer time aka daylight saving time).

Fortunately it is possible to fetch the server timezone. In my case, I get `CET` as the current timezone.

```
mysql> select @@time_zone, @@system_time_zone;
+-------------+--------------------+
| @@time_zone | @@system_time_zone |
+-------------+--------------------+
| SYSTEM      | CET                |
+-------------+--------------------+
1 row in set (0,00 sec)
```

When I try to set `time_zone` to any named timezone other than `SYSTEM`, such as CET, GMT or EST, I get an error. When I list the named timezones I get an empty result. This suggests we need to add all possible named timezones and their offset to UTC and summer time info to our application to be able to detect the current timezone offset.

Can we assume all datetime values we get from MySQL are in the current timezone? Well, not really. UTC_TIMESTAMP() always returns a datetime in UTC. Timestamp values are stored in UTC and converted when fetched/stored to/from the current timezone. Datetime values on the other hand are stored without timezone information and are always returned as stored. Thus, changing the current timezone would only mess upp these values. They are only meaningful if we know in which timezone they were set. The only reasonable assumption is that they are in the `SYSTEM` time zone.'

Thus, what we would need to do is

* when retreiving a datetime,
  * convert it to UTC
  * convert the UTC timestamp to an erlang:timestamp()
* when setting a datetime
  * convert the erlang:timestamp() to the local timezone of the database
  * convert it to the appropriate MySQL type.