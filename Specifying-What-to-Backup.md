By default, DriveBackupV2 backs up the `world` and `plugins` folders inside the folder containing the Minecraft server jar. However, you can specify to backup any file/folder, inside or outside the folder containing the Minecraft server jar.

## `backup-format-timezone`
> Since **1.3.0**

The timezone of the backup zip files' [naming format](https://github.com/MaxMaeder/DriveBackupV2/wiki/Specifying-What-to-Backup#format). Don't know your timezone? Find it [here](https://www.timeanddate.com/time/map/). 

## `backup-list`
The list of files/folders to back up.

An entry is comprised of four things:
- The file/folder path
- The file name format of the zip file to create
- Whether this plugin should create the backup, or just upload it
- Files to not include in the backup (optional)

### `path`
The file/folder path should be the path to the file/folder you want to backup,  relative to the folder your server jar is in. You can learn more about relative file paths [here](http://www.linux.com/training-tutorials/absolute-path-vs-relative-path-linuxunix/).

To avoid overwriting data, `..` only affects the local current working directory.

### `format`
The file name format is the naming scheme of the zip file that will be created, this should contain a timestamp. You can include a timestamp using date and time pattern letters. You can learn more about date and time pattern letters [here](https://github.com/MaxMaeder/DriveBackupV2/wiki/Date-and-Time-Pattern-Letters).

### `create`
Whether to not create a zip backup for the specified path and instead back up a zip backup created by another plugin in the `backup-folder/path` folder.

### `blacklist`
Files/folders in the blacklist will not be included in the backup. An entry should be the path to the file/folder relative to the folder you want to backup, for example:
```yml
blacklist:
- "dontbackup"
- "thesefolders"
- "orthisfile.txt"
```

### An example of a backup list:
```yml
backup-list:
- path: "world"
  format: "'Backup-world-'yyyy-M-d--HH-mm'.zip'"
  create: true
- path: "plugins"
  format: "'Backup-plugins-'yyyy-M-d--HH-mm'.zip'"
  create: true
```

## How do you back up all of the files in the Minecraft server directory?
Backing up all of the files in the folder containing the Minecraft server jar is possible, but not recommended. This is because the backups will contain files not needed to restore or rollback the Minecraft server, and the size of the backups will be increased significantly.

Replace the backup list with the following:
```yml
  - path: "../minecraftServer"
    format: "'Backup-server-'yyyy-M-d--HH-mm'.zip'"
    create: true
    blacklist:
    - "backups"
```

In the text above, replace `"minecraftServer"` with the name of the folder your Minecraft server JAR is in. Don't include the names of parent folders.

Also, replace `"backups"` with the value of the `dir` setting.

If you're on Windows, you need to replace the forward slash in the `path` with a backslash.