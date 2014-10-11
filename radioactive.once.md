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