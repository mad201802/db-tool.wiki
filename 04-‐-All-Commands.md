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

## `list-profiles` - List all connection profiles

To list all connection profiles, use the following command:

```
db-tool list-profiles
```

### `grep` - Search through a database

To search trough a database, this tool is offering multiple options. The user can search for a specific table, column or
value.
A distinction is made between 2 things: the pattern (like) search and the regex search.
The pattern search is used to search for a specific value. The regex search is used to search for a pattern.
They both can be combined and used together. When used together the search will be executed like a AND operation.

