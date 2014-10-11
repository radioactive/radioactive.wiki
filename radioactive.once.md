`radioactive.once()` is just like [radioactive.react](radioactive.react) but with one slight difference. It will only run once.

You can use `radioactive.once()` to leverage radioactive as a flow control library:

```javascript
radioactive.once(function(){
  var name = getNameAsync();
  var lastname = getLastnameAsync();
  return name + " " + lastname;
}, function( e, r ){
  console.log( "Full name is " + r );
})
```

TODO: Instead of passing a callback you can use the returned object, which implements the "then()" method in conformance to [Promises/A+](https://promisesaplus.com/)