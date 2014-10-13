You use this side of the API when you want to publish a datasource as a reactive function.

A notifier is a 'callback' that allows you to say, at a future point in time, that the value you returned from a function is no longer valid. This is the basic of the native reactivity strategy used inside radioactive.

The basic pattern is as follows:

```javascript
function getTimeReactive(){
  // 1. check to see whether we we are in a reactive context
  //    ( ex: inside radioactive.react() )
  if ( radioactive.active() ){
    // 2. request a notifier
    var notifier = radioactive.notifier();
    // 3. schedule the notifier to be called at some point in the future
    setTimeout( notifier, 1000 );
  }
  // 4. return the value
  return new Date().getTime();
}
```

Note: If you omit the call to radioactive.active() and you still call radioactive.notifier()
you may get back "undefined" ( if we are not inside a reactive context ).

The following would also work:

```javascript
function getTimeReactive(){
  var notifier = radioactive.notifier();
  if ( typeof notifier === "function" ) setTimeout( notifier, 1000 );
  return new Date().getTime();
}
```

And there is a third idiom which has a more "functional" flavor to it:

```javascript
function getTimeReactive(){
  radioactive.notifier(function(notifier){
    setTimeout( notifier, 1000 );
  });
  return new Date().getTime();
}
```

In the previous example, the passed block of code will not be called if [radioactive.active()](radioactive.active) is false

