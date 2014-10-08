The great part about dealing with syncified services in reactivity.js is that you can completely forget about their asynchronous nature. You can write sequential, imperative code and things just work as they should.

However, this also means that you are no longer able to do some manual optimizations like sending non interdependent requests in parallel.

Example:


Example:

