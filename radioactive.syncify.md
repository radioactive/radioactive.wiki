Syncify provides an easy method to transform async functions into reactive datasources.

> Warning: Do not Syncify functions that Modify state! Radioactive is a read-only framework.

This is how you would normally use syncify:

```javascript
var asyncFunc = function( param1, param2, callback ){ /* ... */ } 
var syncifiedFunc = radioactive.syncify( asyncFunc )
radioactive.react(function(){
  var result = asyncFunc( "param1", "param2" )
})
```

Some things to keep in mind:
* The async function must take a Node.js style callback as its last parameter
* The call to syncify must occur **outside** of any `radioactive.react` blocks
* The resulting syncifiedFunc is a stateful service

# Understanding Stateful Services

Once you syncify an async function, the resulting function is a bit more involved than a regular function. It has some things "inside": 
* A cache
* A way of keeping track of consumers of data

You don't necessarily have to know this, but it is useful to understand how it works and, in some cases, you may need to configure the cache manually.

# Cache

# Polling

# Manual Refresh

