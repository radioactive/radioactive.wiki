`radioactive.fork` lets you mark specific parts of your code which can be safely parallelized. You can use this to make batches of async requests happen faster.

Let's say you are querying an Ajax service for the names of three users:

```javascript
radioactive.react(function(){
  var n1  = getNameFromAjaxService("john");
  var n2  = getNameFromAjaxService("bob");
  var n3  = getNameFromAjaxService("mike");
  $("#output").text( n1 + " " + n2 + " " + n3 );
})
```

The three AJAX requests will be fired in sequence. This means that, if every request takes 1 second to complete, the complete block will take three seconds.

# Parallelizing Requests

Making these requests fire in parallel is easy:

```javascript
radioactive.react(function(){
  var fork = radioactive.fork();
  var n1  = fork( function(){ return getNameFromAjaxService("john") } );
  var n2  = fork( function(){ return getNameFromAjaxService("bob") } );
  var n3  = fork( function(){ return getNameFromAjaxService("mike") } );
  fork.join();
  $("#output").text( n1 + " " + n2 + " " + n3 );
})
```

What we are telling radioactive is that it does not need to "stop and wait" for the result of these requests. It will get them started and will only stop and wait when it hits the `fork.join()` call.
