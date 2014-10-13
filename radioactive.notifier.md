

Calling `radioactive.notifier()` will return a Notifier instance. 
It may also return undefined if there is no one interested in being notified.

The returned notifier is a function. You can call it at some point in the future to signal that the value you returned has expired.


