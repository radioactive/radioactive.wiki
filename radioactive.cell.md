# Summary

* A Cell is similar to a Javascript Variable.
* You create cells by calling `radioactive.cell()`
* Each Cell can hold one value ( or one error ) at a time
* You can set the value of a cell by using `cell.set( value )` or the shorthand `cell( value )`
* You can then access the value by calling `cell.get()` or the shorthand `cell()`
* If the value you passed when calling `cell.set( v )` was an `instanceof Error`, then calling `cell.get()` will result in that error being thrown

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

When you update the value of a cell, both the new and old values are compared for equality. If they are equal, then the set() operation is aborted. You can pass a custom comparator function.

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



# Referential Transparency

Cells provide referential transparency. You can use simple non-reactive functions and swap them later on