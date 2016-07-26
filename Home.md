### What's it do?
Coterminous allows two JavaScript environments to pretend as if they are side by side, calling functions back and forth, passing promises and events just like regular JavaScript even if they are separated.   This could be scenarios such as between browser tabs, between web workers, browser/server, browsers on different computers.  It would even work if you shipped a physical USB stick back and forth between computers sending messages that way (though that would be slow and expensive so it's not a recommend use).

### How do synchronous calls work?  Does it block somehow?
Nope, All function calls are asynchronous and use promises to signal completion.  You can write synchronous functions locally but when executed via the interface the output will be automatically wrapped to capture output or error messages

### Is it ready to use?
It should be ready for playing with by August 1st, 2016

### Why only JavaScript?
Technically it would work with other languages too as long as they supported storing function references as variables.  You could make it work with the spec once posted, but the current focus of this project is on JavaScript

### How do I connect it with sockets/web workers/something else?
These are transport questions, as an intentional design decision this project focuses on the mechanics of making two JavaScript environments work together and leaves the transports up to the developer.  Creating the transport is super easy and you can use any other libraries to do the heavy lifting.  A transport is an object that has a send function accepting a single JSON object, a receive event which outputs a single JSON object, a disconnect function which hints a transport should shut down, and a disconnected event that signals when a transport has been shut down.