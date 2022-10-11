## overview

the music cog contains commands related to music queues, such as adding songs from youtube or setting the current song to loop

it can be found in music.py within the cogs folder

　
## commands

> **to view the brief descriptions for every command in this cog, use the nashbot™ command "help music"**
> 
> **to view the detailed description, alias list, and usage examples for a command, use the nashbot™ command "help [command name]"**

* _(public)_    `play` : add music from youtube to the current music queue
* _(public)_    `playnext` : add music to the front of the current music queue
* _(public)_    `pause` : pause or unpause the currently playing song
* _(public)_    `skip` : skip the currently playing song
* _(public)_    `loop` : set the currently playing song to loop
* _(public)_    `shuffle` : shuffle the current music queue
* _(public)_    `showqueue` : show the current music queue
* _(public)_    `dequeue` : remove a song from the current music queue
* _(public)_    `clearqueue` : clear the current music queue
* _(nash-only)_ `nashplay` : add a local album to the current music queue
* _(nash-only)_ `nashsave` : download music from youtube to the local filesystem
* _(nash-only)_ `shownash` : show available local music files

　

## other code
* `end_music()` : called during queue destruction sequences to stop ongoing processes
* `np_emoji()` : returns the loop-state appropriate emoji
* `np_msg()` : returns the loop-state appropriate "now playing" message
* `download()` : called during download sequences to download and tag a music file
* `music_loop()` : operates on a music queue, playing music until the queue is empty
* `music_play()` : handles adding music to the queue, and beginning the music loop if needed
* `error_handling()` : error handling specific to the music cog

　
