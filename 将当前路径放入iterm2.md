```tell application "Finder"```
	```set _dir to POSIX path of ((folder of (front window)) as alias)```
```end tell```

```tell application "iTerm"```
	```activate```
	
	```set _current_session to current session of current terminal```
	
	```tell _current_session```
		```write text "cd \"" & _dir & "\""```
	```end tell```
```end tell```