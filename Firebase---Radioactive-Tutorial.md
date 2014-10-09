We should publish this as guest post on the Firebase blog. So it should be self contained. I will start writing this here for now and then move to a place where I can bring in someone from the Firebase team to co-author.

Intro to Radioactive ( from a Firebase user's point of view ).

Radioactive is a new and upcoming API that aims to make working with data easier in Javascript. It unifies different types of datasources and exposes them as simple javascript expressions. You can forget about events and callbacks and write vanilla Javascript. If data changes, locally or on the server, everything is updated automatically.

Get radioactive and radioactive-firebase.

```bash
bower install radioactive-firebase
```

Let's start with a simple example.

```javascript
var ref = new Firebase("...");
```

We will simply console.log() all values.

```javascript
ref.on("value", function(){})
```

Let's do the same using radioactive

```javascript
radioactive.react(function(){
  console.log(rfb("..."))
})
```

Not a big deal. But here's where things get interesting:


You can find a more advanced example here:


CTA:



