# Logs

### SetLog
Arguments: LogName (String), DefaultContent (Table)
If DefaultContent is not provided, it will be set to an empty table.
If LogName is a valid log, the content will be cleared and replaced with DefaultContent.
If LogName is not a valid log, it will be created with DefaultContent.
Returns: CreatedLog (Bool)
CreatedLog will be true if the log was created instead of cleared.
EXTRACT:
```lua
function LogsModule.SetLog(LogName, DefaultContent)
	local CreatedLog = (not not LogsStore[LogName])
	LogsStore[LogName] = DefaultContent or {}
end
```

### AddLog
Arguments: LogName (String), Content (String)
Adds the Content to the provided Log (should it exist, else an error will be naturally thrown.)

### GetLog
Arguments: LogName (String)
Returns the content of the provided log.