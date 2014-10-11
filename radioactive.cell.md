# Summary

* A Cell is similar to a Javascript Variable.
* You create cells by calling `radioactive.cell()`
* Each Cell can hold one value ( or one error ) at a time
* You can set the value of a cell by calling it as a function with one argument: `cell( value )`
* You can then access the value by calling it as a function with no arguments: `cell()`
* If the value you passed when calling `cell( v )` was an `instanceof Error`, then calling `cell()` **will result in that error being thrown**.

Why would you use a cell instead of a regular variable?
Because cells are automatically radioactive. They will notify whenever their contained value changes.

This allows you to easily build radioactive applications:

```javascript
var name = radioactive.cell("Bob");
radioactive.react(function(){
  console.log( name() );
})
setTimeout( function(){ name("Mike") }, 1000 );
```

# Advanced Options

## options.comparator

When you update the value of a cell, both the new and old values are compared for equality. If they are equal, then the `update` operation is aborted. You can pass a custom comparator function.

Comparator defaults to strict equality

```javascript
function compare(a, b){
  return a === b;
}
```

## options.throttle

Introduce a delay between the time the cell is updated and the time the internal update actually happens. This is particularly useful when you are using a cell as an intermediate storage for data coming from a UI element. For example:

```javascript
var name = radioactive.cell("", { throttle: 300 });
$("#name-input").on("keyup", function(e){
  name( $(this).val() );
});
```

# Using Cells as Callbacks

Cells also implement the Node.js style callback interface. 

```javascript
cell( error, value )
```

You can pass them directly as callbacks.

```javascript
var resultCell = radioactive.cell()

// you can pass the cell directly as a callback
asyncFunc( resultCell );

// no need to wrap it inside a superfluous callback
asyncFunc( function( e, r ){ resultCell(e, r) } );
```

# Referential Transparency

Cells are designed in such a way that they can be used interchangeably with regular functions. You can have a `name` cell representing the name of a user.
You can later replace this name cell with a datasource.
The datasource can be local, remote, or even a stream. It doesn't matter.

This is a VERY powerful concept because it allows you to model the "Model To View" part of your app in terms of pure function transformations.