# How `db-tool` Works
## General Architecture

| Packages   |  Description  |
|:--:|:--|
|cli|Contains the `DbToolCommand`, the main command for the CLI that you have to enter (`db-tool`). It's extensions are in the `subcommands` directory. They form the available command set `create-profile`, `grep`, `list-profiles` and `list-tables`. This directory also contains the definitions for the different command options like `-tr` and the `SupportedDatabases` enum.|
|console||
|database||
|drivers||
|exceptions||
|files||
|utils||

## CLI
## JDBC
## Printing