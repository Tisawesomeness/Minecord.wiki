# Minecord's Goals

## What Minecord Should Be

### Be Useful
Minecord's mission is to provide commands and services that are useful to people playing Minecraft.

### Be Easy to Use
There's no point in making a command if nobody knows how to use it! Commands should have intuitive syntax, use plain language, give clear error messages, and do what you expect. Minecord should work out-of-the-box. A user should be able to start by executing a command with no arguments, and find out exactly how to make the command do what they want.

### Be Powerful
"Be Easy to Use" means that people who bought Minecraft yesterday can use the bot. Similarly, "Be Powerful" means that advanced and technical Minecraft players or developers can find Minecord useful.

### Be Customizable
Server owners and users should be able to tailor the bot to their own needs as much as possible in an intuitive way.

### Be Lightweight
On the user side, the bot should be fast, responsive, and require little bandwidth. On the hosting side, the bot should use little memory, processing power, disk space, and network resources.

### Be Reliable
The public bot should be up 24/7. All commands (except when ratelimited, banned, or disabled) should be processed and give a response. Users should never see exceptions or encounter bugs, even if the cause is out of Minecord's control. The bot should be able to withstand heavy spam. The reliability should be enforced through thorough testing.

### Be Secure
Every command should check if the user has the correct permissions and prevent revealing unseen channels. Admin commands must be elevated only, so no unauthorized user should ever be elevated. Bot developers must check periodically for vulnerabilities in the bot, its dependencies, and its host.

### Be Accessible
The bot should be accessible to users on any device in many languages. The bot should be accessible to users with temporary or permanent disabilities, including sight, hearing, cognitive, learning, emotional and behavioural disabilities. Users with only a keyboard should be able to access all features.

### Be Self-Hoster Friendly
Self-hosters should be able to run the bot with only a Java installation and a valid token. Configuration should be easy and straightforward. Administration commands may be more complex than user commands, as long as anyone can use them after reading documentation in the help command and the wiki.

### Be Developer Friendly
Any developer with basic knowledge of Java should be able to start working on the project. The codebase should be clean and stay clean so that features can be added quickly and easily. The project should be light on dependencies.


## What Minecord Should Not Be

### A Minecraft to Discord chat link
There are hundreds (yes, hundreds, just ask the [JDA discord](https://discord.gg/0hMr4ce0tIk3pSjp)) of bots out there that do this. If you want to link Minecraft and Discord chat, use [DiscordSRV](https://www.spigotmc.org/resources/discordsrv.18494/) or something similar. Minecord's goal is to do what these bots can't.

### A plugin or mod
Minecord does not require a Minecraft server to run. You simply invite it to your Discord server and execute commands.

### A NameMC Clone
The Mojang API does not provide information such as skin history and global recent name changes. To provide this information, the bot must build a database of every requested player over a long time. Websites such as [NameMC](https://namemc.com/) and [MCSkinHistory](https://mcskinhistory.com/) already have a database built over many years, so it is best to simply link to these websites instead of building another NameMC from scratch. However, if NameMC ever releases a stable API, we will gladly add plenty of new username features.

### Permission-heavy
One of Minecord's goals is to be lightweight, and another is to be secure. Part of this is to request permissions and use gateways only when necessary. For this reason, welcome messages (requires expensive member caching), changing channel topics (uses lots of requests, frowned upon by Discord), and voice features (multiple reasons) will not be added.

### Annoying
Minecord must not annoy users, non-users, or server owners. The bot must never `@everyone` or `@here` except when specifically requested by a user with permission. Vote locking must only be used when necessary for spam prevention purposes.

### A general-purpose bot
Minecord's purpose is to provide Minecraft-related commands. Non-Minecraft commands may be added if they *could* be used for a Minecraft-related purpose, or they are useful enough to staff for bot management purposes. It is best if moderation commands are left to the moderation bots, and music commands are left to the music bots.

### An Idle Miner
Many, many bots offer games where you mine for virtual items. Minecord is not one of them.