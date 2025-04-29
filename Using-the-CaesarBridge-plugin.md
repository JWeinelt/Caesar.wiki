> [!WARNING]
> This feature is still **work in progress.** It may not be finished yet or may contain bugs.

The `CaesarBridge` plugin is the allrounder for either connecting servers to Caesar or providing commands on every server.

The plugin provides two modes:
- **Instance mode:** Used for connecting single server outside of CloudNET with Caesar.
- **Bridge mode:** Default mode. Provides globally registered in-game commands to all sub servers.

### Using the `instance` mode
As `CaesarBridge` uses the **bridge mode** by default, you have to enable it by yourself. To do so, just run the command `/caesar mode instance`.
> [!TIP]
> You need to have the permission ``caesar.admin.mode`` in order to execute the command!

Now, CaesarBridge is using the instance mode. You have to [provide an API key]() in order to activate and use it.