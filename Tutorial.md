In this brief tutorial you will learn:

* How to get the radioactive library
* How to use radioactive to write better Javascript when dealing with data
* How to integrate different datasources using the 

# Running reactive code

Radioactive can run code for us. We simply pass any function to radioactive.react().

```javascript
radioactive.react(function(){
  console.log("Hello World");
})
```

This will only run once. And then it will stop forever. Because we are not using any radioactive datasources.

Let's use a built-in radioactive datasource called radioactive.time(). It simply returns the time. But its value changes every 1000ms aprox.

```javascript
radioactive.react(function(){
  console.log("The time is " + radioactive.time() );
})
```

The previous snippet will run forever. Printing "The time is 00000000" over and over again every one second.

Notice that there is nothing special about radioactive.time(). It is simply a Javascript function. In fact you can call it just like a normal function ( no need to wrap it inside radioactive.react() ).

```javascript
console.log("The time is " + radioactive.time() );
```

> Rule 1: Reactive datasources are plain old Javascript functions

Since this is just a function, you can do as you please:

```javascript
function tomorrow(){ return radioactive.time() + 1000 * 60 * 60 * 24 }
radioactive.react(function(){
  console.log("Let's go our for lunch. How about " + tomorrow() + " ?" );
})
```

Which also shows us another pretty neat rule:

> Rule 2: Reactivity is transparently inherited

The `tomorrow()` function inherited the reactive nature of radioactive.time(). If you were using multiple reactive datasources this would also work. No matter how many functions you place on top. Reactivity "bubbles up the stack" automatically if you wish.

## Stopping a Loop

So we have this loop running forever. You may be asking yourself. How do we stop it?

```javascript
var limit = 10;
radioactive.react(function(){
  if ( limit-- == 0 ) radioactive.stop();
  console.log("The current time is " + radioactive.time() );
})
```

Or alternatively:

```javascript
var stopper = radioactive.react(function(){
  console.log("The current time is " + radioactive.time() );
})
setTimeout( stopper , 10000 );
```

Don't worry about stopping loops for now. You rarely have to. We will talk about Reactive Loop Lifecycle in a while.
But first, let's get to the fun part

# Working With Different Datasources

The true power of radioactive is appreciated when you have to work with any number of datasets ( which is usually the case for most developers ).

Let's start with an Ajax call to a remote server.

There are many ways of doing this.

1. Use a specialized [third party module](https://github.com/radioactive/radioactive/wiki/Modules) for the library at hand ( like node's http, or jQuery ajax )
2. Use [radioactive.syncify](https://github.com/radioactive/radioactive/wiki/radioactive.syncify) to transform an async datasource into a reactive function.

We will go with number 2 + jQuery's super flexible Ajax support.

```javascript
var jsonp = radioactive.syncify(function( url, cb ){
  $.ajax(...)
})

radioactive.react(function(){
  var data1 = jsonp("").name
  // TODO: find an interesting example
})
```

Notice how we are calling async services without using callbacks.

At this point, a little warning is in place:

> Only use Radioactive to work with services that READ data

The reason is that you have no control as to how many times each service will be invoked under the covers.





```


Working with Radioactive is a 3 step process:

1. Publish: Transform your datasources to functions
2. Transform: Do whatever it is you want to do using plain old Javascript. Including updating the UI
3. Consume: Use radioactive.react or radioactive.once to execute your code

Let's take a look at each step:

# 1. Publish

1. Check to see if there is already a radioactive module for the datasource you want to publish. For example, there are modules for jQuery ajax, Node.js Filesystem API.
2. Publish the data on your own. This is actually quite simple. You can find a tutorial.
3. You may not even need to Publish our datasource as a radioactive function. Sometimes all you need are cells.


# 2. Transform

radioactive functions are 100% javascript functions

# 3. 
