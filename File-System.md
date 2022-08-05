### Function
```c
FileSystem_EnableLog(bool:enable);
```
This function allows you to enable or disable log messages.

### How to use?
```c
public OnGameModeInit()
{
	// Enable
	FileSystem_EnableLog(true);

	// Disable
	FileSystem_EnableLog(false);
	return 1;
}
```