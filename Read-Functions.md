## overview

nashbot™ uses several custom read functions so that message formats are consistent and easy to make project-wide changes to

they can be found in read.py within the nashbot package folder

　
## read functions

* `embed()` : reads the given embed, returning a reference to the message containing the embed
* `paginated()` : reads a given set of pages in the form of a paginated embed
* `help_paginated()` : reads the main help command content in the form of a paginated help menu embed
* `quiz()` : reads the specified quiz in form of a paginated quiz menu embed
* `quote()` : reads the given quote or set of quotes using one or more messages as required
* `official()` : reads the given quote, along with the given emoji positioned on either side of it
* `err()` : reads the given error message, along with the warning emoji positioned on either side of it
* `file()` : reads the specified file, returning a reference to the message containing the file
* `reminder_list()` : reads the given list of reminders in the form of a paginated embed, or the given quote if the list is empty

　
