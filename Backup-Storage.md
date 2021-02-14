You can specify where backups are stored, how many to store, and more.

## Settings

### `backup-thread-priority`
The priority of the backup thread, relative to the minimum priority. This is set to zero by default so backups cause the least amount of server lag possible. If backups are taking too long, You can increase this value up to a maximum of nine.

### `keep-count`
How many backups to keep remotely before deleting the oldest one. You can set this to `-1` to disable automatic deletes. This is set to twenty by default.

### `local-keep-count`
How many backups to keep locally before deleting the oldest one. You can set this to `-1` to disable automatic deletes. This is set to zero by default.

### `zip-compression`
> Since **v1.3.6**

The compression level of the backup ZIP files. Typically, a higher compression level means a smaller file. You can set this between zero and nine, with nine being the highest compression level. Set this to `-1` to use the default.

### `disable-saving-during-backups`
> Since **v1.3.8**

If this is set to `false`, saving will not be disabled during backups. Apparently turning back on auto-saving after a backup lags some servers.

### `dir`
The path to the folder to save backups in locally. This should be relative to the folder containing the Minecraft server jar. This is set to `backups` by default.

### `destination`
The path to the folder to save backups in on the remote server. This should be relative to the remote root folder. This is also set to `backups` by default.