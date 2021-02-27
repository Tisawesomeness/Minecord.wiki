# Adding a New Command

## A Basic Command

To create a command, you need to create a class that `extends Command` and implement both required methods. Here's what a simple command might look like:

```java
public class DiamondCommand extends Command {
    public String getId() {
        return "diamond";
    }
    public void run(String[] args, CommandContext ctx) {
        if (args.length == 0) {
            ctx.showHelp();
            return;
        }
        String receivingPlayer = args[0];
        if ("me".equalsIgnoreCase(receivingPlayer)) {
            ctx.warn("You can't give a diamond to yourself!");
        } else {
            ctx.reply("You gave a diamond to " + receivingPlayer);
        }
    }
}
```

`getId()` is what the user will type in after the prefix to trigger your command. Since the ID is "diamond", `&diamond` will trigger the command.

`run(String[] args, CommandContext ctx)` is called whenever the command is executed.

- `String[] args` is an array of arguments separated by spaces. For example, `&diamond zero one two` will set `args` to `[zero, one, two]`. If the user types `&diamond` by itself, *the array will be empty.* Remember to check if the array is long enough!
- `CommandContext ctx` contains all the fields and methods you need to run the command. `ctx.reply(...)` is used here, which simply sends a reply.

Other reply methods, such as `ctx.warn(...)` or `ctx.err(...)` are used to send messages formatted like a warning/error. In most cases, the appropriate emote will be added to the message (such as :warning:)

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
- `IHiddenCommand` - Hides the command from `&help`.
- `IMultiNameCommand` - The command will run when its display name in ANY language is typed out, not just the current language.
- `IShortcutCommand` - Marks the command as a shortcut for another (advanced).
 will be executed when 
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
public void run(String[] args, CommandContext ctx) {
    if (args.length == 0) {
        ctx.showHelp(); // Cooldown not triggered yet, showing help won't make users wait
        return;
    }
    ctx.triggerCooldown(); // Cooldown timer started, everything below here is on cooldown
    String receivingPlayer = args[0];
    if ("me".equalsIgnoreCase(receivingPlayer)) {
        ctx.warn("You can't give a diamond to yourself!");
    } else {
        ctx.reply("You gave a diamond to " + receivingPlayer);
    }
}
```

Cooldowns and cooldown pools are defined in the config, so make sure to edit `config.yml` and enable cooldowns for your command.

## Customizing Help

todo...

## Adding a Module

todo...

## Testing

todo...

## A Few Other Notes

### Callback Exceptions

Handling callbacks with `completableFuture.whenComplete(...)` will NOT automatically log and reply when the callback (not the future itself) throws an exception, so you must either:

- build a callback with `ctx.newCallbackBuilder(completableFuture)` which will automatically handle uncaught exceptions (preferred)
- build a callback with `FutureCallback.builder(completableFuture)` and set `ctx.handleException(ex)` as the uncaught handler
- wrap the callback in a `try/catch` and pass the uncaught exception to `ctx.handleException(ex)`

This is important so the user receives feedback if something goes wrong, rather than the bot never replying.