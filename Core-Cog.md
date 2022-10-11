## overview

the core cog contains commands core to nashbot™ functionality, such as shutting down or restarting the bot

it can be found in core.py within the cogs folder

　
## commands

> **to view the brief descriptions for every command in this cog, use the nashbot™ command "help nashbot"**
> 
> **to view the detailed description, alias list, and usage examples for a command, use the nashbot™ command "help [command name]"**

* _(public)_    `restart` : restart nashbot™
* _(public)_    `botlink` : get an invite link for nashbot™
* _(public)_    `serverlink` : get an invite link for the current server
* _(public)_    `help` : show the help menu
* _(nash-only)_ `shutdown` : shut down nashbot™
* _(nash-only)_ `stopembeds` : deactivate all currently active embeds
* _(nash-only)_ `purge` : purge messages from the current channel

　

## other code
* `error_handling()` : error handling specific to the core cog
* `safe_shutdown()` : called during shutdown/restart sequences to stop ongoing processes
* `deactivate_embeds()` : deactivates all active embeds
* `error_handling()` : error handling specific to the core cog
* `CustomHelp` : custom help command class containing custom help message formatting
> * `page_tables()` : returns formatted lists of all commands in a cog
> * `num_cmds()` : returns a description of how many commands there are in a cog
> * `send_bot_help()` : the help command when called without parameters
> * `send_cog_help()` : the help command when called on a cog
> * `send_command_help()` : the help command when called on a single command
> * `send_error_message()` : the help command when called with invalid parameters

　
