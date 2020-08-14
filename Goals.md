# Minecord's Goals

## What Minecord Should Be

### Be Useful
Minecord's mission is to provide commands and services that are useful to people playing Minecraft.

### Be Easy to Use
There's no point in making a command if nobody knows how to use it! Commands should have intuitive syntax, give clear error messages, and do what you expect. Minecord should work out-of-the-box. A user should be able to start by executing a command with no arguments, and find out exactly how to make the command do what they want.

### Be Powerful
"Be Easy to Use" means that people who bought Minecraft yesterday can use the bot. Similarly, "Be Powerful" means that even highly technical SciCraft players can find Minecord useful.

### Be Customizable
Server owners should be able to tailor the bot to their own needs as much as possible.

### Be Lightweight
On the user side, the bot should be fast and responsive. On the hosting side, the bot should use little memory, processing power, disk space, and network resources.

### Be Reliable
The public bot should be up 24/7. All commands (except when ratelimited, banned, or disabled) should be processed and give a response. Users should never see exceptions or encounter bugs, even if the cause is out of Minecord's control. The bot should be able to withstand heavy spam. Achieving this will require thorough testing.

### Be Secure
Every command should check if the user has the correct permissions and prevent revealing unseen channels. Admin commands must be elevated only, and likewise no unauthorized user should ever be elevated. The bot and its host should not be vulnerable to any common or uncommon security vulnerabilities.

### Be Self-Hoster Friendly
Self-hosters should be able to run the bot with only a Java installation and a valid token. Configuration should be easy and straightforward.

### Be Developer Friendly
Any developer with basic knowledge of Java should be able to start working on the project. The codebase should be clean and stay clean so that features can be added quickly and easily.


## What Minecord Should Not Be

### A Minecraft to Discord chat link
There are hundreds (yes, hundreds, just ask the [JDA discord](https://discord.gg/0hMr4ce0tIk3pSjp)) of bots out there that do this. If you want to link Minecraft and Discord chat, use [DiscordSRV](https://www.spigotmc.org/resources/discordsrv.18494/) or something similar. Minecord's goal is to do what these bots can't.

### A plugin or mod
Minecord does not require a Minecraft server to run. You simply invite it to your Discord server and execute commands.

### Permission-heavy
One of Minecord's goals is to be lightweight, and other is to be secure. Part of this is to request permissions and use gateways only when necessary. For this reason, welcome messages, changing channel topics, and voice features will not be added.

### A general-purpose bot
Minecord's purpose is to provide Minecraft-related commands. Non-Minecraft commands may be added if they *could* be used for a Minecraft-related purpose, or they are useful enough to staff for bot management purposes. It is best if moderation commands are left to the moderation bots, and music commands are left to the music bots.

### An Idle Miner
Many, many bots offer games where you mine for virtual items. Minecord is not one of them.