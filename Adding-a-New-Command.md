# Title

## A Basic Command

To create a command, you need to create a class that `extends Command` and implement both required methods. Here's what a simple command might look like:

```java
public class DiamondCommand extends Command {
    public String getId() {
        return "diamond";
    }
    public Result run(String[] args, CommandContext ctx) {
        if (args.length == 0) {
            return ctx.showHelp();
        }
        String receivingPlayer = args[0];
        if ("me".equalsIgnoreCase(receivingPlayer)) {
            return ctx.warn("You can't give a diamond to yourself!");
        }
        return ctx.reply("You gave a diamond to " + receivingPlayer);
    }
}
```

`getId()` is what the user will type in after the prefix to trigger your command. Since the ID is "diamond", `&diamond` will trigger the command.

`run(String[] args, CommandContext ctx)` is called whenever the command is executed.

- `String[] args` is an array of arguments separated by spaces. For example, `&diamond zero one two` will set `args` to `[zero, one, two]`. If the user types `&diamond` by itself, *the array will be empty.* Remember to check if the array is long enough!
- `CommandContext ctx` contains all the fields and methods you need to run the command. `ctx.reply(...)` is used here, which sends a message to the user and returns success.

The run method must return a `Result`, which is usually `SUCCESS` (the command worked), `INVALID_ARGS` (the user didn't use the command correctly), `WARNING` (the user messed up), or `ERROR` (something else messed up). You can return these Results directly, or use `ctx.reply(...)`, `ctx.invalidArgs(...)`, `ctx.warn(...)`,  or `ctx.err(...)` to send a message *and* return the correct Result at the same time.

Now that the command has been created, **make sure to add it to the list of commands in `CommandRegistry`.**

```java
Command[] commands = {

                new DiamondCommand(), // <---- Added here

                new ProfileCommand(),
                new HistoryCommand(),
                new UuidCommand(),
                ...

```

Now your command should be fully functional!

## Customizing the Command

You can change how your command works by implementing one of these marker interfaces:

- `IElevatedCommand` - Makes the command admin-only.
- `IGuildOnlyCommand` - Restricts the command to be guild-only, using it in DMs will warn the user.
- `IHiddenCommand` - Hides the command from `&help`
- `IShortcutCommand` - Marks the command as a shortcut for another (advanced).

The module the command belongs to can be changed by overriding `getModule()`, or by extending an abstract module class (such as `AbstractUtilityCommand`)

```java
@Override
public Module getModule() {
    return Module.PLAYER;
}
```

## Setting Cooldowns

To add cooldowns to a command, you must call `ctx.triggerCooldown()`. You should ideally call this right before any expensive computation, but after syntax error messages and redirects to help, so users only have to wait through the cooldown if they actually make the command do work.

```java
public Result run(String[] args, CommandContext ctx) {
    if (args.length == 0) {
        return ctx.showHelp(); // Cooldown not triggered yet, showing help won't make users wait
    }
    ctx.triggerCooldown(); // Cooldown timer started, everything below here is on cooldown
    String receivingPlayer = args[0];
    if ("me".equalsIgnoreCase(receivingPlayer)) {
        return ctx.warn("You can't give a diamond to yourself!");
    }
    return ctx.reply("You gave a diamond to " + receivingPlayer);
}
```

Cooldowns and cooldown pools are defined in the config, so make sure to edit `config.yml` and enable cooldowns for your command.

## Customizing Help

todo...

## Adding a Module

todo...

## Internationalization

todo...

## Testing

todo...