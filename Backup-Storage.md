You can specify where backups are stored, how many to store, and more.

## Settings

### `backup-thread-priority`
The priority of the backup thread, relative to the minimum priority. This is set to one by default so backups cause the least amount of server lag possible. If backups are taking too long, You can increase this value up to a maximum of ten.

### `keep-count`
How many backups to keep remotely before deleting the oldest one. You can set this to `-1` to disable automatic deletes. This is set to twenty by default.

### `local-keep-count`
How many backups to keep locally before deleting the oldest one. You can set this to `-1` to disable automatic deletes. This is set to zero by default. 

If set to `-1`, a local backup will still be made and kept till it is uploaded to the remote storage(s).

### `zip-compression`
> Since **v1.3.6**

The compression level of the backup ZIP files. Typically, a higher compression level means a smaller file. You can set this between one and nine, with nine being the highest compression level. This is set to one by default.

### `disable-saving-during-backups`
> Since **v1.3.8**

If this is set to `false`, saving will not be disabled during backups. Apparently turning back on auto-saving after a backup lags some servers.

### `local-save-directory`
The path to the folder to save backups in locally. This should be relative to the folder containing the Minecraft server jar. This is set to `backups` by default.

### `remote-save-directory`
The path to the folder to save backups in on the remote server. This should be relative to the remote root folder. This is also set to `backups` by default.