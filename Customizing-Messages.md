All public-facing messages can be customized or disabled entirely.

## Messages

### `send-in-chat`
Whether public-facing messages should be enabled at all. If this is disabled, they will still be sent in the Minecraft server console. This is enabled by default.

### `no-perm`
What to say to a player who attempts to perform an action they don't have permission to do. This message will be sent regardless of whether `send-in-chat` is enabled.

### `backup-start`
What to say to all players when a backup starts.

### `backup-complete`
What to say to all players when a backup is complete

### `next-backup`
What to say to all players when an interval-based backup is complete, along with `backup-complete`.

### `next-schedule-backup`
What to say to all players when an interval-based backup is complete, along with `backup-complete`. "%DATE" is replaced with the date/time of the next backup.

### `next-schedule-backup-format`
The format of the time/date represented by "%DATE" in the `next-schedule-backup` message, represented by date and time pattern letters. You can learn more about date and time pattern letters [here](https://github.com/MaxMaeder/DriveBackupV2/wiki/Date-and-Time-Pattern-Letters).