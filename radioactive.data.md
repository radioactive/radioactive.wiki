`radioactive.data` provides an easy way to bring data into radioactive.
You can usually start coding your apps and rely on radioactive.data for the basic integrations.
As your requirements grow you can move into more advanced patterns and third party modules.

`radioactive.data` provides simple strategies for:

* AJAX/JSON datasources
* HTML UI input elements

Working with `radioactive.cell` and `radioactive.data` can get you a long way.

# AJAX / JSON

`radioactive.data(url)`

# HTML UI Elements

* `radioactive.data('#input-id-selector')`
* `radioactive.data('.input-class-selector')`
* `radioactive.data(inputElement)`

# HTML UI Elements ( Bidirectional Cells )

```javascript
var name = radioactive.data('#input-id-selector', true);
```