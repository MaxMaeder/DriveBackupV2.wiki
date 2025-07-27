To back up files on your server to any cloud service, you first need to link your account(s) with the plugin.

## Linking your account

### Google Drive

Simply run `/drivebackup linkaccount googledrive`.

### OneDrive

Simply run `/drivebackup linkaccount onedrive`.

_Note that while the lifetime of the (onedrive) link is relatively long, in some cases it may expire or be revoked._
_Due to API limitations we do not have the means to warn in advance of that happening._
_If you get an error saying something like 'the grant is expired' 'user must sign in again' rerun the linking progress._

### Dropbox

Simply run `/drivebackup linkaccount dropbox`.

You will be prompted to go to the Authenticator and enter a code displayed in the server chat.
Follow the on-screen instructions, then return to your Minecraft client.
If everything went okay, you should see "Your ___ account is now linked" and provide a short summary on when backups will take place and what will be backed up in the chat.

The respective backup method will be enabled once you've finished linking your account.
