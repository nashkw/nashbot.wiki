## overview

the debug cog contains commands used during development, such as shortcutting quiz results or testing emoji unicode conversion

it can be found in debug.py within the cogs folder

　
## commands

> **to view the brief descriptions for every command in this cog, use the nashbot™ command "help debug"**
> 
> **to view the detailed description, alias list, and usage examples for a command, use the nashbot™ command "help [command name]"**

* _(nash-only)_ `emojisets` : display emoji sets as reactions to test unicode conversion
* _(nash-only)_ `msgtruth` : test how a message is actually received by a command function
* _(nash-only)_ `dlshow` : list all downloaded music folders, and how many files they contain
* _(nash-only)_ `dlforget` : remove music download history
* _(nash-only)_ `dlpurge` : purge the music downloads folder of all files
* _(nash-only)_ `quizresult` : view a result of a nashbot™ quiz
* _(nash-only)_ `quizresults` : list all possible results of a nashbot™ quiz

　
## other code
* `test_eset()` : attempt to add all emojis in a set to embeds as reactions
* `error_handling()` : error handling specific to the debug cog

　
