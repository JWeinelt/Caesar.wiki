> [!WARNING]
> This feature is still **work in progress.** It may not be finished yet or may contain bugs.

With Caesar, you are able to create **console commands.** These are used in the Caesar CLI.

We have to register commands through the `Registry`:
```Java
getRegistry().registerCommand("test", new ConsoleCommand("test").withAlias("test2"));
```
Now, the command is registered, but does nothing when executed. For that, we have to create class extending `ConsoleCommandExecutor`:
```Java
public class ExampleCommand extends ConsoleCommandExecutor {
	@Override
	public void onCommand(@Notnull String[] args, @Notnull String label) {
		// Excutes when command is entered in Console
	}
}
```

In the registry object, we have to tell which executor we want to be used:
```Java
new ConsoleCommand("test").withExecutor(new ExampleCommand);
```
