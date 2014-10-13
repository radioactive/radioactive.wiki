Radioactive is designed with one purpose in mind. To make it extremely easy and transparent for developers to do Functional Reactive Programming within Javascript.

This requires two things:
* Expose every possible datasource as a simple javascript function
* Provide services that monitor for changes and handle asynchronicity in the backend in a way that is transparent to the developer

# Within Radioactive Everything is a Function

Inside radioactive.react() loop, every possible datasource is exposed as a function.

* Local data
* Remote ( async ) data
* Streams of data
* Streams of remote data
* Etc...

This means that you will never get to deal with Callbacks or events from within the loop. That's Radioactive's promise to you.

So, when you used to do this:

```javascript
ajax( "http://foo.com/bar.json", function( err, res ){
  
})
```

You can now do this:

```javascript
var data = ajax( "http://foo.com/bar.json" );
```

In fact. Even radioactive cells ( the analog to javascript "variables" ) expose their data through a function like interface.
This allows you as a developer to treat every possible datasource as a function. No matter where data comes from. Complete Referential Transparency.




