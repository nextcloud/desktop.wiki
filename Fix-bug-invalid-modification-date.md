We provide the following script to help recovery of server state due to the bug generating invalid modification date for files stored on server:

[script for server side fixing of invalid dates](https://raw.githubusercontent.com/nextcloud-gmbh/mtime_fixer_tool_kit/master/solvable_files.sh)

Please always use the latest version.

To call this script follow those steps:

1. Copy the file in nextcloud folder on server
2. Call it with the following arguments: `./solvable_files.sh <path to storage folder without trailing /> <mysql|pgsql> <database host> <database user> <database password> <database name> <user of the webserver> <list|fix>`

If you call it with `list` last argument it should generate a list of the files with invalid modification date.

If you call it with `fix` last argument it fixes all files and server database.

As a last step it is necessary to scan the files on the storage.

```
sudo -u www-data php <path to nextcloud install>/occ files:scan --all
```