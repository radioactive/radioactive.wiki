We should publish this as guest post on the Firebase blog. So it should be self contained. I will start writing this here for now and then move to a place where I can bring in someone from the Firebase team to co-author.

# Intro to Radioactive ( from a Firebase user's point of view ).

Radioactive is a new and upcoming Javascript API that aims to make working with data easier in Javascript. It unifies different types of datasources and exposes them as regular expressions. You can forget about events and callbacks and write vanilla Javascript code. If data changes, locally or on the server, everything is updated automatically.

Radioactive has built-in support for firebase data streams.

```bash
bower install radioactive
```

Let's start with a simple example.

```javascript
radioactive.react(function(){

  var name = radioactive.data("https://xxx.firebaseio.com/");

})
```



