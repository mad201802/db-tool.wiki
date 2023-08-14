# All Available `db-tool` Commands

## Overview

| command | description                                |
|---------|--------------------------------------------|
| `create-profile` | Create a new profile for `db-tool`         |
| `list-profiles`  | List all locally available profiles        |
| `grep`           | Grep-like tool to search through databases |
| `list-tables`    | List all tables from a database            |


## Commands

### `create-profile` - Create a new connection profile

To create a new connection profile, use the following command:

```
db-tool create-profile -n [NAME] -h [HOST] - p [PORT] -db [DATABASE_NAME] -u [USERNAME] -pw [PASSWORD] -t [DATABASE_TYPE] -d [DRIVER_PATH] -o [OUTPUT_PATH]
```

The profile will be saved in the `profiles` folder.
With the `-d` option you can specify the path to the driver jar file. If you don't specify the path, the tool will only
use the predefined drivers (MySQL, PostgreSql and SQLite).

The Database Type can be one of the following:

- MYSQL
- SQLITE
- OTHERS

MySQL and SQLite are tested and should work. The OTHERS type is not tested and may not work.

It is important to correctly handle all possible errors/exceptions. For example, if the user enters a wrong database
type, the tool should print an error message and exit.
Also, a wrong driver path should be handled correctly. If the config file is invalid, the tool should print an error message and exit.

If the computer is not connected to the internet and the user tries to connect to an external database, the tool should print an error message and exit.
In general, the tool should not crash, but print an valuable error message and exit.

### `list-profiles` - List all connection profiles

To list all connection profiles, use the following command:

```
db-tool list-profiles
```

### `grep` - Search through a database

To search through a database, this tool is offering multiple options. The user can search for a specific table, column or value.
A distinction is made between the pattern (like) search and the regex search.
The pattern search is used to search for a specific value. The regex search is used to search for a pattern.
They both can be combined and used together. When used together the search will be executed like an AND operation.

#### Pattern search

To search for a specific value, use the following command:

```
db-tool grep -p [PROFILE_NAME] -tp [TABLE_PATTERN] -cp [COLUMN_PATTERN] -vp [VALUE_PATTERN]
```

The `-tp` option is used to specify the table pattern. Therefore, only the tables matching the pattern will be
searched for.
The `-cp` option is used to specify the column pattern. Therefore, only the columns matching the pattern will be
searched for.
The `-vp` option is used to specify the value pattern. Therefore, only the values matching the pattern will be
searched for.
You also have the option to use multiple patterns of the same type. This effects the search like an `AND`
operation.

Here is a example that will search in the table `users` or `admin` in the column `name` for values that start
with `f`:

```
db-tool grep -p [PROFILE_NAME] -tp "users" -tp "admin" -cp "name" -vp "f*"
```

#### Regex search

`db-tool` is also offering a regex search in addition to the pattern search. To use the regex search, use the following
command:

```
db-tool grep -p [PROFILE_NAME] -tr [TABLE_REGEX] -cr [COLUMN_REGEX] -vr [VALUE_REGEX]
```

The `-tr` option is used to specify the table regex. Therefore, only the tables matching the regex will be searched for.
The `-cr` option is used to specify the column regex. Therefore, only the columns matching the regex will be
searched for.
The `-vr` option is used to specify the value regex. Therefore, only values matching the regex will be searched for.
You also have the option to use multiple regex of the same type. This effects the search like an `AND`
operation.
Regex Searches may be very inefficient, because they are executed on the client side.

Here is a example, that will search in the `users` or `admin` table in the `name` column for the value that starts
with `f`:

```
db-tool grep -p [PROFILE_NAME] -tr "users|admin" -cr "name" -vr "^f.*"
```

#### Combining pattern and regex search

If you want to, for example, search the table `users` in the column `name` for values that only contain
characters from `a` to `l`, you can use the following command:

```
db-tool grep -p [PROFILE_NAME] -tp "users" -cp "name" -vr "^[a-l]*$"
```