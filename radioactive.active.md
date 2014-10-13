`radioactive.active()` is a function that returns true if called within a reactive context ( ex: inside a [radioactive.react()](radioactive.react) loop ).

You usually call this function before requesting a [radioactive.notifier()](radioactive.notifier).