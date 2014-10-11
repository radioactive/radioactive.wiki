The [radioactive.react()](radioactive.react) loop is the workhorse in Radioactive.
You will find yourself creating tons of loops. And, in some cases, loops within loops.

It is useful to understand what is going on behind the curtains

# How does the loop work?

In its most basic form, the loop runs from top to bottom. It will run once and then wait for a change notification. At that moment, it will run again.

1. execute `expr`
2. listen for a notification event
3. as soon as this happens, go to (1)

If the loop has to stop to wait for data to arrive from the server


# Lifecycle

## The loop hierarchy

Loops are implicitly created in a hierarchy. If you create a loop 