We provide the following script to help recovery of server state due to the bug generating invalid modification date for files stored on server:

[script for server side fixing of invalid dates (called `solvable_files.sh`)](https://raw.githubusercontent.com/nextcloud-gmbh/mtime_fixer_tool_kit/master/solvable_files.sh)

[script for server side scan of group folders (called `scan_group_folders.sh`)](https://raw.githubusercontent.com/nextcloud-gmbh/mtime_fixer_tool_kit/master/scan_group_folders.sh)

Please always use the latest version.

To call this script follow those steps:

1. Copy the file in nextcloud folder on server
2. Call it with the following arguments: `./solvable_files.sh <path to storage folder without trailing /> <mysql|pgsql> <database host> <database user> <database password> <database name> <list|fix> <noscan|scan>`

If you call it with `list` argument it should generate a list of the files with invalid modification date.

If you call it with `fix` argument it fixes all files and server database.

If you call it with `scan` argument it automatically triggers a scan of each modified file.

As a last step it is necessary to scan the files on the storage (unless you used the `scan` last argument).

```
sudo -u www-data php <path to nextcloud install>/occ files:scan --all
```

If you use group folders feature, you also need to run a specific script to also scan files in the group folders:
```
sudo -u www-data ./scan_group_folders.sh
```

In case affected files from group folders are in the trash bin or are old versionned files thay may not have the correct state in the server database. In that situation you can run the following script to fix database state:
```
./fix_group_folders.sh <path to storage folder without trailing /> <mysql|pgsql> <database host> <database user> <database password> <database name>
```
