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

**Name [str]**<br>
The string name for the command.

**Aliases [table [str]]**<br>
A table of aliases for the command, alternative keywords that may be used to execute the command.

**MinimumRank [number]**<br>
The smallest rank needed to use the command.

**CommandFunction [function(X)]**<br>
A function that will be called to execute the command, "X" will be passed.<br>
View the documentation for "X" (Context) here:<br>
https://github.com/SetAsync/AdminSystem-DOCS/wiki/Context<br>

**Unauthorised [function(Player)]**<br>
A function that will be called if the player's rank does not meet MinimumRank.<br>
If you do not provide this Unauthorized parameter, the default one will be used as seen in the following extract:<br>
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