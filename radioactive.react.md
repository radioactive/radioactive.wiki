`radioactive.react(expr)` is just a convenient abstraction. What the underlying code does is:

1. execute `expr`
2. listen for a notification event
3. as soon as this happens, go to (1)