# Managing Minecord

## Elevation

In order to use any of the below commands, you must be **elevated**. Elevation is dangerous: any elevated user can execute arbitrary code. So be careful to:

- Elevate only if necessary.
- Only elevate people you know and trust well.
- Require all elevated users to have 2FA enabled.
- If an authorized user gets elevation, shut down the bot until they are demoted and the cause is fixed.

By default, all owners defined in the config will be elevated. Add yourself as an owner to be the first elevated user, and from there you can promote others. **Removing an owner from the config does not automatically demote them.**

### Commands

To elevate a user, use `&promote <user`.

To de-elevate a user, use `&demote <user>`.

**All elevated users can elevate others.**

### Demoting Offline

If you need to demote someone while the bot is offline, open the database (default `minecord.db` in the `minecord` folder) in your favorite SQLite editor (there are free ones online) and execute this query, replacing `?` with the user ID.

```sql
UPDATE user SET elevated = FALSE WHERE id = ?;
```

## Bans

Sometimes people will spam the bot, try to break into it, or just cause problems. Sometimes entire guilds are making trouble. In that case, use `&ban user|guild <id>` to ban them. Any commands executed in a banned guild or by a banned user will fail *silently*.

Use the same command again to unban that user/guild. You can check if someone is banned with `&ban <id>`.

## Bot Management

- `&settings <guild id> admin [setting] [value]` - Change the bot's settings for another guild.
- `&name <guild id> [name]` - Changes the bot's nickname per-guild. Enter nothing to reset.
- `&reload` - Reloads all config files, resources, and the database. Resources can be changed while the bot is running by replacing them directly in the JAR file.
- `&shutdown [now]` - Shuts down the bot. `&shutdown` does a clean shutdown, while `&shutdown now` immediately exits. **Only use `&shutdown now` in emergencies or development environments.**

## Messaging

- `&say <channel> <message>` - Makes the bot send a message to the channel.
- `&msg <user> <message>` - Makes the bot send a private message to the user.

## Information

- `&guild <guild id> admin` - Show info and ban status for another guild.
- `&role <role id> admin` - Show role info for any role.
- `&user <user id> admin [mutual]` - Show info, ban status, and elevation for a user outside of the current guild. Include `mutual` to show mutual guilds, but be careful, since this **will brick the shard on large bots**.
- `&settings <guild id> admin` - View settings for another guild.

## Stats

- `&usage [command|category]` - Lists how often commands are used.

## Debugging

- `&info admin` - Displays bot info, including used memory and boot time.
- `&perms <channel id> admin` - Test permissions for any channel.
- `&test` - A test command that can be changed to test out new features.

### Debug Command

`&debug [option]` prints out useful debug information. `debugMode` must be enabled in the config. Possible options are:

- `JDA` - Lists all shards and their ping times. Gateway ping is how long it takes to connect to the Discord API, and rest ping is how long it takes to send and receive back a request.
- `threads` - Dumps all the current threads, sorted by status.
- `region` - Counts how many guilds are in each region.
- `item` - Get the number of times an item search has succeeded and failed.
- `pools` - Lists all cooldown pools and their estimated cache sizes.
- `cooldownCache [pool]` - Gets stats for a cooldown pool cache, or for all of them combined.
- `guildCache/channelCache/userCache` - Gets stats for one of the three database caches. Useful for debugging either slow response times or high memory usage.

`&debug all` will print out all debug results.

## Eval

**This is an extremely powerful and extremely dangerous command.**

Sensitive info such as the bot token are cleaned from input and output. However, **there is no guarentee** that all sensitive info will be cleaned. Remember to:

- Always execute in a private server or in DMs.
- Test out the code privately before sharing the result publicly.
- Never request the bot token.
- Never print out all values of the JDA or the config.

The command is `&eval <js>`.

### Variables

- `ctx` - Contains all the info needed to execute a command.
- `bot` - The entry point for Minecord.
- `jda` - The current instance of the JDA library belonging to the current shard.
- `sm` - The ShardManager, used to get information that may be spread out across multiple shards.
- `config` - Everything defined in `config.yml`.
- `lang` - All language-specific information.
- `dbCache` - The cache for all the users, channels, and guilds in the database. Requesting something that isn't in the cache will load it from the database.
- `event` - The MessageReceivedEvent that triggered the eval command.
- `user` - The user executing the eval.
- `channel` - The channel the eval was triggered in.
- `guild` - The guild the eval was triggered in. Not available in DMs.
- `member` - The user executing the eval, with extra information specific to the current guild. Not available in DMs.

### Echo Example

```js
var msg = Java.type("java.lang.String").join(" ", ctx.args);
channel.sendMessage(msg).queue();
```

Note that any method that returns a `RestAction` does nothing on its own. You must follow it up with a `.queue()`, `.complete()`, or `.submit()` to send the request.

### Storage

The `storage` variable is a Java `Map<String, Object>` that functions with Javascript types. Anything placed in storage will be kept until the bot is reloaded.

Use `storage.put("key", value)` to put a value in storage, and `storage.get("key")` to retrieve it.

### Getting Help

Eval uses the Rhino engine to execute Javascript code. See [the docs](https://docs.oracle.com/javase/8/docs/technotes/guides/scripting/prog_guide/javascript.html) for information on accessing Java from scripts.

Executing `help(obj)` will ilst all public fields and methods of that object. All modifiers except `static` are not shown for brevity. Help for Javascript objects (in the form `{key: value}`) returns a `ScriptObjectMirror`, which is only accessible from Java. In that case, use `JSON.stringify(obj)` instead.

Check out the [JDA docs](https://github.com/DV8FromTheWorld/JDA) for more help.