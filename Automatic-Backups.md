DriveBackupV2 supports two types of automatic backups; interval-based backups and schedule-based backups. 

## Interval-Based Automatic Backups
Interval-based backups run at an interval and are on by default. 

### `delay`
How often to run a backup (the interval), in minutes. By default, this is set to 60 minutes. 
If 

Schedule-Based Automatic Backups are enabled, this setting will be ignored.

Set this to -1 to disable interval-based automatic backups.

## Schedule-Based Automatic Backups
Schedule-based backups run at each specified day of the week/time combination.

### `scheduled-backups`
Whether schedule-based backups are enabled. Enabling schedule-based backups will disable interval-based backups.

### `schedule-timezone`
The timezone the times in the schedule are in. Don't know your timezone? Find it [here](https://www.timeanddate.com/time/map/).

Some examples:

| Location      | Timezone |
|---------------|----------|
| Chicago, USA  | -05:00   |
| Paris, France | +02:00   |

### `backup-schedule-list`
The list of the days/times to run a backup.

An entry consists of two things
- The day(s) to run the backup on
- The time to run the backup at

#### `days`
The day(s) to run the backup on should be a list comprised of one or more of the following:
- Days of the week: `sunday`, `monday`, `tuesday`, `wednesday`, `thursday`, `friday`, or `saturday`
- Groups of days: `weekdays` or `weekends`
- All days: `everyday`

#### `time`
The time to run the backup should be in 24-hour format. If the time is before 10 o'clock, there must be a zero in front of the hour. 

For example: 03:00 (3 AM) or 13:00 (1 PM).

#### An example of a backup schedule list:

```yml
backup-schedule-list:
- days: 
  - "sunday"
  - "wednesday"
  time: "05:00"
- days: 
  - "monday"
  - "thursday"
  time: "23:30"
```

## Other Automatic Backup Settings

### `backups-require-players`
Whether automatic backups should be disabled if there hasn't been any new player activity since the last backup. This is on by default.