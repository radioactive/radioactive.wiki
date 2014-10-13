While `radioactive` is designed to be a **low level API**, we decided include a few popular datasources. This allows you to get started writing you app without thinking too much about the underlying integrations. As your requirements grow you can move into more advanced patterns and [third party modules](Modules).

`radioactive.data` provides out of the box support for:

* AJAX/JSON datasources
* HTML UI input elements
* Firebase References

Working with `radioactive.cell` and `radioactive.data` can get you a long way.

# AJAX / JSON

`radioactive.data(url)`

Proxies to [jQuery.getJSON()](http://api.jquery.com/jquery.getjson/)

```javascript
  var images = radioactive.data("http://api.flickr.com/services/feeds/photos_public.gne?jsoncallback=?",{
    tags: "mount rainier",
    tagmode: "any",
    format: "json"
  })
```
# HTML UI Elements

## Streaming data from the UI

* `radioactive.data('#input-id-selector')`
* `radioactive.data('.input-class-selector')`
* `radioactive.data(inputElement)`

##  Bidirectional Streams ( binding data INTO the UI )

Passing true as a second argument will cause radioactive to give you a bidirectional [radioactive.cell](radioactive.cell) back.

You can use this cell to both read and write data.

```javascript
var name = radioactive.data('#input-id-selector', true);
```

The UI element must exist at the time of cell creation. The cell will take its initial value from the value of the input.

For more advanced UI datasources see the [third party modules](Modules).

# Firebase Streams

* Include the Firebase javascript client
* Setup Authentication in the Firebase client if needed
* Use radioactive.data passing a `firebaseio.com` URL

```javascript
radioactive.data("https://xxx.firebaseio.com/data");
```

