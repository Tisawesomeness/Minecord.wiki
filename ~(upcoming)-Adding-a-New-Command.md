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

`getId()` is what the user will type in after the prefix to trigger your command. Since the ID is "diamond", `&diamond` will trigger the command. Command IDs must only contain ASCII lowercase letters and numbers, and must start with a letter.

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

## Customizing Command Behavior

You can change how your command works by implementing one of these marker interfaces:

- `IElevatedCommand` - Makes the command admin-only.
- `IGuildOnlyCommand` - Restricts the command to be guild-only, using it in DMs will warn the user.
- `IHiddenCommand` - Hides the command from `&help`.
- `IMultiNameCommand` - The command will run when its display name in ANY language is typed out, not just the current language.
- `IShortcutCommand` - Marks the command as a shortcut for another (advanced).
 will be executed when 

The category the command belongs to can be changed by overriding `getCategory()`, or by extending an abstract category class (such as `AbstractUtilityCommand`)

```java
@Override
public Category getCategory() {
    return Category.PLAYER;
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

## Customizing Aliases and Help

The command's display name and help is defined for each language in the translation files, located in `src/mian/resources/lang/` directory. The bot looks for keys in the format `command.<category>.<command_id>.<property_name>`. See below for an example.

```properties
command.player.profile.name=profile
command.player.profile.description=Get info on a Minecraft account
command.player.profile.usage=<player>
command.player.profile.aliases=p,player
command.player.profile.help=\
  `{0}profile <player>` - Shows information for a Minecraft account.\n\
  Includes username, UUIDs, name history, skin, capes, avatar, and more.\n\
  - `<player>` can be a username or UUID.\n\
  Use `{0}help usernameInput` and `{0}help uuidInput` for more help.
command.player.profile.examples=\
  - `{0}profile Tis_awesomeness`\n\
  - `{0}profile LadyAgnes`\n\
  - `{0}profile f6489b797a9f49e2980e265a05dbc3af`\n\
  - `{0}profile 069a79f4-44e9-4726-a5be-fca90e38aaf5`
```

- `name` - The display name of the command, usually the same as the command's ID for English. Names should contain only ASCII lowercase letters and numbers, and must not start with a number.
- `description` - The description of the command that shows in `&help <category>`.
- `usage` - The text that describes how people should use the command. **This does not affect how the command is processed, you must validate the input yourself.**
  - `<>` = required argument
  - `[]` = optional argument
  - `argument?` = true/false argument
  - Everything else is literal
- `aliases` - A comma-separated list of command aliases. Aliases follow the same rules as command names.
- `help` - This is what shows up when a user requests help for the command. `{0}` is the prefix and `{1}` is the bot's @mention. Markdown is allowed. Talk about what the command does, what each argument is, the allowed formats for each argument, and how to get more help if applicable. This will use the description if omitted.
- `examples` - A list of examples of how to use the command. Try to cover every "feature" of the command and add headers if there are a lot of examples.

A command will run if the user requests the command by:

- Its ID
- Its display name in the current language (in all languages if the command implements `IMultiNameCommand`)
- Any of its aliases in the current language

If `gradle check` passes, there are no name conflicts between commands.

If the help menu needs extra information, such as a config value, override the `getHelpArgs(...)` method to add more data.

```java
@Override
public Object[] getHelpArgs(String prefix, String tag) {
    return new Object[]{prefix, tag, "this is assigned to {2}", "this is assigned to {3}"};
}
```

## Adding a Category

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