
These are some incomplete low level notes on how radioactive-firebase was implemented.
The idea is to use this integration as an example of how you have to think about datasources when building your own integration strategy.

You don't need to know this in order to use either radioactive or radioactive-firebase. But if you want to integrate radioactive to other libraries then you may learn a thing or two.

Bottomline: Firebase makes it really easy. The reason is that Firebase takes care of the two issues when building syncified services.

A firebase Ref is an async stream of data ( fourth quadrant on the radioactive 2x2 datasource matrix ). 
Let's examine one example:
* Open a Firebase Ref ( stream )
* The stream is empty for a while. Nothing happens
* First value arrives. We now have a value
* Second value arrives. We need to invalidate. And so on...