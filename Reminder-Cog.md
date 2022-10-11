## overview

the reminder cog contains commands related to reminder functionality, such as setting reminders or restoring archived reminders

it can be found in reminder.py within the cogs folder

　
## commands

> **to view the brief descriptions for every command in this cog, use the nashbot™ command "help reminder"**
> 
> **to view the detailed description, alias list, and usage examples for a command, use the nashbot™ command "help [command name]"**

* _(public)_    `setreminder` : set a reminder in the current channel
* _(public)_    `reminders` : show all reminders set in the current channel
* _(public)_    `delreminder` : archive a reminder from the current channel
* _(public)_    `archives` : list all reminders archived from the current channel
* _(public)_    `dearchive` : restore a reminder archived from the current channel 
* _(nash-only)_ `allreminders` : list all reminders set across all channels
* _(nash-only)_ `allarchives` : list all reminders archived from all channels
* _(nash-only)_ `reminderpurge` : clear all reminders in a channel

　

## other code
* `switch_db()` : switch the database a reminder is in (current reminders to archived reminders or vice versa)
* `switch_from_list()` : switch the database a reminder is in based on a given reminder list
* `get_rlist()` : return a list of reminders based on channel and archive status
* `error_handling()` : error handling specific to the reminder cog

　
