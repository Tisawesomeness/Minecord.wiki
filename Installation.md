# Installation

1. Download and unzip the [latest release](https://github.com/Tisawesomeness/Minecord/releases/latest).
2. Put `minecord.jar` and all bundled `.json` files in the same folder.
3. [Create a Discord bot](https://discord.com/developers/applications). You will need to create a bot user.
4. Put the Discord bot token in `config.json`.
5. Customize `config.json` as much as you like. See [the wiki page](https://github.com/Tisawesomeness/Minecord/wiki/Config) for details.
6. Run the bot with `java -jar minecord.jar`.
7. Deploy slash commands to all servers by typing `@Minecord deploy`, replacing `@Minecord` with a ping to the bot.

## Command-Line Arguments
- `-c <path/to/config.json>` - Defines a custom path to the config.json. Defaults to the current directory.
- `-t <token>` - Overrides the token provided in the config.

## Admin Commands

See [here](https://github.com/Tisawesomeness/Minecord/wiki/Admin-Commands) for a list of admin commands.
