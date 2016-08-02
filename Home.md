### What's it do?
Coterminous allows two JavaScript environments to pretend as if they are side by side, calling functions back and forth, passing promises and events just like regular JavaScript even if they are separated.   This could be scenarios such as between browser tabs, between web workers, browser/server, browsers on different computers, multiple browser tabs on different computers conntected to a server via web workers using socket connections all passing objects like neighbors.  It would even work if you shipped a physical USB stick back and forth sneaker net style.

### How do synchronous calls work?  Does it block somehow?
Nope, All function calls are asynchronous and use promises to signal completion.  You can write synchronous functions locally but when executed via the interface the output will be automatically wrapped to capture output or error messages

### Is it ready to use?
Yes :-)

### Why only JavaScript?
Technically it would work with other languages too as long as they supported storing function references as variables.  You could make it work with the spec once posted, but the current focus of this project is on JavaScript

### How do I connect it with sockets/rest/something else?
Coterminous focuses on making JavaScript environments work together and leaves the transports up to the developer.
The developer knows more about the specifics of their project, trying to account for all the possibilities would create bloat and still probably not meet your needs.  The transport interface is just four pieces:
* a send function accepting a single JSON object, 
* a receive event which outputs a single JSON object, 
* a disconnect function which hints a transport should shut down, 
* and a disconnected event that signals when a transport has been shut down.

### Seriously?  I have to do build the transport layer myself?
Yeah, but it's ok; check out this [example](https://github.com/tobes31415/coterminous-js-messageport/blob/master/src/messagePort.js). It's mostly formatting and error handling, the real work is tiny. Here are two pre-built transports which you can use directly, or as examples to get you started 
* [loop-back transport](https://github.com/tobes31415/coterminous-js-loopback) for testing purposes, and 
* [MessagePort Transport](https://github.com/tobes31415/coterminous-js-messageport) for use with web workers.  

### Which browsers/servers are supported?
Coterminous uses ES6 so will only work natively on browsers/servers that support ES6 such as Chrome, Firefox, and Node 6.  It does use webpack to consolidate the published version into a single file though so you don't need to worry about module support.  If you want to use Coterminous on older platforms you will need to use a transpiler such as [Babel](https://babeljs.io/) or [Traceur](https://github.com/google/traceur-compiler/wiki/Getting-Started) to convert it to ES5.