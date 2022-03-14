# Context
Passed into CommandFunction.

### Notification
Arguments: Player (Object), Notification (Dictionary)
Notification dictionary to include:
```
Title = str
Text = str
```

### GetPlayersFromString
Arguments: Player (Object), String (String)
Returns a list of players indicated by the string.
EG: "me", "others", "all", "alex"
Returns a table of results, regardless of the amount.

### SetCameraObj
Arguments: Player (Object), Object (Object)
Sets the Player's CameraSubject to Object from the client.

### Message
Arguments: Player (Object), Message (Dictionary)
Dictionary:
```
Title = string
Text = string
From = string
```