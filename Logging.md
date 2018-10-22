# Automatic Logging

**In Development**

Automatic logging is included. It can be enabled by editing adding the appropriate AppSettings keys:

- `Cardknox.EnableLogging`: `enabled`
- `Cardknox.LogLocation`: `~/App_Data/Log/cardknox_{0:MMddyyyy}.log`

The `Cardknox.LogLocation` key can be app-specific by prepending the `~` character or it can be absolute by omitting it.

- `Cardknox.LogLocation`: `/var/log/cardknox/{0:MMddyyyy}.log`
- `Cardknox.LogLocation`: `C:\Temp\Cardknox\{0:MMddyyyy}.log`