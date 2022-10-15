## overview

several custom discord command error classes are used throughout the project for sake of code readability

they can be found in errs.py within the nashbot package folder

　
## error classes

* `FailedSearch` : indicates a search has been unsuccessful, typically as the result of a user-given parameter
* `NotInVChannel` : indicates the target user is not currently in a voice channel
* `NoVClient` : indicates that nashbot™ is not currently playing music
* `TooSmall` : indicates the target is too small to carry out a given operation
* `BadArg` : indicates a given argument is invalid for use in the target operation
* `NotAllowed` : indicates that the user is not allowed to take a given action
* `GlobalCheckFailure` : indicates that the user is currently mid-command sequence and therefore should be ignored

　
