# Logs

### SetLog
Arguments: LogName (String), DefaultContent (Table)<br>
If DefaultContent is not provided, it will be set to an empty table.<br>
If LogName is a valid log, the content will be cleared and replaced with DefaultContent.<br>
If LogName is not a valid log, it will be created with DefaultContent.<br>
Returns: CreatedLog (Bool)<br>
CreatedLog will be true if the log was created instead of cleared.<br>
EXTRACT:<br>
```lua
function LogsModule.SetLog(LogName, DefaultContent)
	local CreatedLog = (not not LogsStore[LogName])
	LogsStore[LogName] = DefaultContent or {}
end
```

### AddLog<br>
Arguments: LogName (String), Content (String)<br>
Adds the Content to the provided Log (should it exist, else an error will be naturally thrown.)<br>

### GetLog<br>
Arguments: LogName (String)<br>
Returns the content of the provided log.<br>