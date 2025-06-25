## Datatypes In SQLite

> SQLite uses a more general dynamic type system. In SQLite, the datatype of a value is associated with the value itself, not with its container.

[The Advantages Of Flexible Typing](https://www.sqlite.org/flextypegood.html)

> As of version 3.37.0 (2021-11-27), SQLite provides STRICT tables that do rigid type enforcement, for developers who prefer that kind of thing.

## Database encoding (UTF-8, UTF-16BE or UTF-16LE)

StackOverflow, [Check the encoding of text in SQlite](https://stackoverflow.com/a/4532789)
> You can test the encoding with this pragma:
> ```
> PRAGMA encoding;
> ```
> You **cannot change the encoding** for an existing database. To create a new database with a specific encoding, open a SQLite connection to a blank file, run this pragma:
> ```
> PRAGMA encoding = "UTF-8";
> ```
> And **then create your database**.

## Case-sensitivity

https://www.sqlite.org/lang_expr.html#:~:text=Important%20Note%3A%20SQLite%20only%20understands,LIKE%20'Æ'%20is%20FALSE.
> SQLite only understands upper/lower case for ASCII characters by default. The LIKE operator is case sensitive by default for unicode characters that are beyond the ASCII range. For example, the expression 'a' LIKE 'A' is TRUE but 'æ' LIKE 'Æ' is FALSE. The ICU extension to SQLite includes an enhanced version of the LIKE operator that does case folding across all unicode characters.

## STRICT Tables

## Primary key

Primary key as a table constraints can consist of more than 1 columns. The point of a primary key is to give a non-null unique handle to each row in the table.

## Datetime

[Date And Time Functions](https://sqlite.org/lang_datefunc.html)
```sql
SELECT date(); -- time now
```

[2.2. Date and Time Datatype](https://www.sqlite.org/datatype3.html)
1. `TEXT` as ISO8601 strings ("YYYY-MM-DD HH:MM:SS.SSS").
2. `REAL` as Julian day numbers, the number of days since noon in Greenwich on November 24, 4714 B.C. according to the proleptic Gregorian calendar.
3. `INTEGER` as Unix Time, the number of seconds since 1970-01-01 00:00:00 UTC.

Applications can choose to store dates and times in any of these formats and freely convert between formats using the built-in [date and time functions](https://sqlite.org/lang_datefunc.html).

## Generated column

[3.4. The GENERATED ALWAYS AS clause](https://sqlite.org/lang_createtable.html)

[Generated Columns](https://sqlite.org/gencol.html)

[There is no `TIMESTAMP` column type](https://sqlite.org/forum/info/e1e8621517bbad4aef016b860fcd1187cd811e4ddaed13c5d6f77947576f8f49)

## Constraint enforcement

[4. Constraint enforcement](https://sqlite.org/lang_createtable.html)

## [Single quotes vs double quotes](https://www.sqlite.org/quirks.html#double_quoted_string_literals_are_accepted)

1. Single quotes are for strings.
2. Double quotes are for identifiers.

[3.8. NOT NULL constraints](https://www.sqlite.org/lang_createtable.html)
> NOT NULL constraints are not verified during queries, so a query of a column might produce a NULL value even though the column is marked as NOT NULL, if the database file is corrupt.

[Efficiently checking if a TEXT column exclusively contains integers or floating point numbers (as strings)](https://sqlite.org/forum/info/6952c2332c166396)

## [SQLite Foreign Key Support](https://www.sqlite.org/foreignkeys.html)
