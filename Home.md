### What's it do?
Coterminous allows two JavaScript environments to pretend as if they are side by side, calling functions back and forth, passing promises and events just like regular JavaScript even if they are separated.   This could be scenarios such as between browser tabs, between web workers, browser/server, browsers on different computers, multiple browser tabs on different computers conntected to a server via web workers using socket connections all passing objects like neighbors.  It would even work if you shipped a physical USB stick back and forth sneaker net style.

### How do synchronous calls work?  Does it block somehow?
Nope, All function calls are asynchronous and use promises to signal completion.  You can write synchronous functions locally but when executed via the interface the output will be automatically wrapped to capture output or error messages

### Is it ready to use?
It should be ready for playing with by August 1st, 2016

### Why only JavaScript?
Technically it would work with other languages too as long as they supported storing function references as variables.  You could make it work with the spec once posted, but the current focus of this project is on JavaScript

### How do I connect it with sockets/web workers/something else?
These are transport questions; as an intentional design decision, this project focuses on the mechanics of making two JavaScript environments work together and leaves the transports up to the developer.  Creating the transport is super easy and you can use any other libraries to do the heavy lifting.  A transport is an object that has a send function accepting a single JSON object, a receive event which outputs a single JSON object, a disconnect function which hints a transport should shut down, and a disconnected event that signals when a transport has been shut down.

### Seriously?  I have to do that myself?
This repo _will_ include a loop back transport for testing purposes, and there is a plan to implement web workers in the very near future, but otherwise yes.  This allows you the possibility to work with almost any configuration you can come up with and it will work and lots of combinations of libraries without introducing dependencies.

### Which browsers/servers are supported?
Coterminous uses ES6 so will only work natively on browsers/servers that support ES6 such as Chrome, Firefox, and Node 6.  It does use webpack to consolidate the published version into a single file though so you don't need to worry about module support.  If you want to use Coterminous on older platforms you will need to use a transpiler such as [Babel](https://babeljs.io/) or [Traceur](https://github.com/google/traceur-compiler/wiki/Getting-Started) to convert it to ES5.