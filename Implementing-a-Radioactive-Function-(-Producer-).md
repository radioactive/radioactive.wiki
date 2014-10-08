The first thing you need to understand when implementing a radioactive function is how radioactivity actually works. In summary:

A normal expression works this way:
* execution starts
* returns a value

A radioactive expression works this way:
* execution starts
* requests a `radioactive.notifier()`
* returns a value
* executes the Notifier at some point in the future to signal that the value is no longer valid

The consumer of this function ( whoever requested the return value ) will receive a notification as soon as you execute the notifier. The consumer can then decide to reevaluate the expression.

Lets create a function that returns the current time and invalidates its return value one second after it is requested. The correct way to do this is. Within your function:

```coffeescript
get_time_reactive = ->
  # request a notifier
  # we check to see if reactivity is active
  if reactivity.active()
    notifier = reactivity.notifier()
    timeout = null
    notifier.on 'connect', ->
      # we know that at least one consumer is interested in being
      # notified when our value changes
      # we create a timeout that will call notifier in one second
      # ( which is a function itself )
      timeout = setTimeout notifier, 1000

    notifier.on 'disconnect', ->
      # no consumers are interested at this point
      # we clear the timeout to avoid wasting resources
      # the 'connect' event may be fired again at some point in the future
      clearTimeout timeout

  # and we can finally return the value
  new Date( ).getTime( )
```

In most cases this is all you need to get going.
But there are a few more optimizations that you can apply in certain conditions.

For example:

```coffeescript
get_time_reactive = ->
  reactivity.notifier ( notifier ) ->
    timeout = null
    notifier.on 'connect',    -> timeout = setTimeout notifier, 1000
    notifier.on 'disconnect', -> clearTimeout timeout

    # we have our basic connect/disconnect logic in place
    # but what happens if we know that in 10 seconds into the future time stops forever
    # and we can guarantee our value won't change again. it is important that we let our
    # consumers know about this so they can clean their resources as well
    # we should call destroy. this will free up resources
    # calling destroy will immediately fire the ‘disconnect’ and ‘destroy’ events
    timeout2 = setTimeout notifier.destroy, 10 * 60 * 1000

    # we don’t want that timer to extend into the future
    # if the notifier gets destroyed by someone else ( which means that nobody cares anymore )
    # it would be a good idea to clean it up if the notifier is destroyed we can listen to the 'finally' event.
    # note that the 'finally' event will be fired in both cases:
    # * whether the notifier was destroyed by ( calling `notifier.destroy()` )
    # * or by the framework
    notifier.on 'finally', ->
      clearTimeout timeout2

  # and we can finally return the value
  new Date( ).getTime( )
```

This may seem overkill for such a simple function. But when dealing with remote services
or complex pub/sub frameworks, proper use of these hooks are vital to avoid memory leaks.

The final function with no comments:

```coffeescript
get_time_reactive = ->
  reactivity.notifier ( notifier ) ->
    timeout = null
    timeout2 = setTimeout notifier.destroy, 10 * 60 * 1000
    notifier.on 'connect',    -> timeout = setTimeout notifier, 1000
    notifier.on 'disconnect', -> clearTimeout timeout
    notifier.on 'finally',    -> clearTimeout timeout2
  new Date( ).getTime( )
```

## When is `connect` fired?

As soon as there is someone interested in listening for changes.

## When is `disconnect` fired?

* When the list of potential listeners drops to zero. This gives you a chance to stop a polling behavior for example ( Note that the amount of listeners can go up again at this point, in which case `connect` is fired )
* It is also fired right before the `finally` event is fired.

## When is `finally` fired?

When the `Notifier` is no longer required. This may happen for two reasons:
* Whoever requested a `Monitor` ( upstream ) may have `monitor.destroy()`ed it
* We destroyed the `Notifier` ourselves because we know it will no longer be needed ( for some reason we know there will be no further changes to the return value of our function )