By unifying datasources, Radioactive allows you to treat them all as if they were the same thing.
For example, the datasource `name()` can refer to:

* A local immutable datasource
* A local stream of values
* A remote immutable datasource ( an AJAX call to a service that we know won't change )
* A remote stream of values ( ex: a Firebase endpoint )

This means that you abstract yourself from the 'type' of datasource you are dealing with when building your app. In fact, you can start with functions returning static values to build the first version of your UI.
You can then change some of these functions for [radioactive.cell](radioactive.cell)s and add some interactivity.
You can finally connect remote datasources.

Your intermediate code - the code that transforms the data and draws the UI - does not need to know where things are coming from or how often they change.

Bottomline:

* Radioactive allows you to code in a purely functional style ( by declaring transformations )
* Radioactive allows you to abstract yourself from where the data comes from

Note: The reason cells are also functions is precisely this. So you don't have to deal with more than one way of referring to data.