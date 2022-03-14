# AdminSystem Wiki


Example Command:
```lua
{
	Name = "ping";
	Aliases = {};
	MinimumRank = 1;
	CommandFunction = (function(Context)
		Context.Run.Notification(Context.Player, {
			Title = "Pong";
			Text = "Everything's working.";
		})
	end);
	Unauthorised = (function(Player)
		Player:Kick("How did you hear of this strange command?")
	end);
};
```

**Name [str]**
The string name for the command.

**Aliases [table [str]]**
A table of aliases for the command, alternative keywords that may be used to execute the command.

**MinimumRank [number]**
The smallest rank needed to use the command.

**CommandFunction [function(X)]**
A function that will be called to execute the command, "X" will be passed.
View the documentation for "X" (Context) here:
https://github.com/SetAsync/AdminSystem-DOCS/wiki/Context

**Unauthorised [function(Player)]**
A function that will be called if the player's rank does not meet MinimumRank.
If you do not provide this Unauthorized parameter, the default one will be used as seen in the following extract:
```lua
local function Unauthorised(Player)
	game.ReplicatedStorage:WaitForChild("Events").Notification:FireClient(Player,{
		Title = "Unauthorised.";
		Text = "You don't meet the rank requirements for this command.";
	})
end
local Success, Error = pcall(function()
	(Command.Unauthorised or Unauthorised)(Player)
end)
if not Success then
	print("Failed to call unauthorised function.")
	Unauthorised(Player)					
end
```