> **co·ter·mi·nous**  
> kōˈtərmənəs
> 
> adjective
>    having the same boundaries or extent in space, time, or meaning. [[Google](https://www.google.ca/webhp?sourceid=chrome-instant&rlz=1C1CHBF_enCA698CA698&ion=1&espv=2&ie=UTF-8#q=define%3A%20coterminous)]

### What's it do?
Coterminous allows JavaScript environments to pass Objects, Dates, RegExps, Functions, Promises, Subscriptions, and all the primitives back and forth as if they were running locally.  It even supports sending graphs with Cycles!

* browser tab <--> browser tab
* browser tab <--> server
* browser tab <--> web worker
* browser tab <--> web worker <--> another browser tab
* browser tab <--> web worker <--> server <--> another web worker on a different computer <--> another browser tab
* two computers not connected to the internet, passing information back and forth via sneaker net

### Is it ready to use?
Yes :-)

### How do I Install it?
You can add it to your project via bower, or npm depending which is more appropriate for your project. 

* bower install coterminous-js --save
* npm install coterminous-js --save

### How do I use it?
Typically you define a root namespace on one or both sides of a connection  
```
Coterminous.root({
   hello : function ( ) { return "world"; }
});
```   
Then you create your transport   
``` 
var transport = Coterminous_MessagePort( messagePort ); 
```   
Then you connect
```
Coterminous.connectTransport(transport);
or
Coterminous.connect(transport).then(function(remoteInterface)
{
    remoteInterface.hello().then(Do other stuff);
});
```

### How Performant is it?  Can I use this in Production?
Coterminous significantly reduces the up front Dev and Maintenance cost compared to traditional RPC solutions in exchange for increased run time processing and memory use.  Beyond that keep in mind that any exchange between contexts requires at least one, sometimes two messages.  Coterminous tries to cut down on superfluous messages but if you make one million function calls, that's still a lot of messages.  You will probably get significantly more performance gains by considering how you are structuring your api calls to reduce chatter and flatten dependencies then by shaving a few ms off of a parsing function.

To communicate between tabs on a desktop computer, Coterminous would definitely be a good option.
To communicate between tabs via a node server, might still be an ok option but you'd want to minimize the breadth of the api and/or consider load balancing options if you'll have lots of clients.  (Coterminous should work if you use sticky load balancing)

### Where do functions actually execute?
Functions always execute in the context that they were defined.  Proxies will be automatically created when you pass a function reference between contexts.  Invoking the proxy will send a message to the originating context that includes the arguments and the result will be sent back to the proxy once execution is complete.  If you return a promise, the response will delay until your promise resolves/rejects.  Coterminous uses [duck typing](https://github.com/tobes31415/coterminous-js/wiki/Duck-Typing) So you are not restricted to any one specific Promise implementation

### How do synchronous calls work?  Do they block somehow?
Nope, All function calls are asynchronous and use promises to signal completion.  You can write synchronous functions locally but when executed via Coterminous the output will be automatically wrapped to capture output or error messages asynchronously.

### Why only JavaScript?
Technically it would work with other languages too as long as they supported reflection and storing function references as variables.  You could make it work with the spec once posted, but the current focus of this project is on JavaScript

### How do I connect it with sockets/rest/something else?
Coterminous focuses on making JavaScript environments work together and leaves the transports up to the developer.  Trying to account for all the possibilities would create bloat and still probably not meet the needs of your project.  The transport interface uses [duck typing](https://github.com/tobes31415/coterminous-js/wiki/Duck-Typing), and is just four pieces, so you can easily make the transport that's right for you.  Transports have:
* a send function accepting a single JSON object, 
* a receive subscription which outputs a single JSON object, 
* a disconnect function which hints a transport should shut down, 
* and a disconnected subscription that signals when a transport has been shut down.

### Seriously?  I have to do build the transport layer myself?
Yeah, but it's ok; check out this [example](https://github.com/tobes31415/coterminous-js-messageport/blob/master/src/messagePort.js). It's mostly formatting and error handling, the real work is tiny. Here are two pre-built transports which you can use directly, or as examples to get you started 
* [loop-back transport](https://github.com/tobes31415/coterminous-js-loopback) for testing purposes, and 
* [MessagePort Transport](https://github.com/tobes31415/coterminous-js-messageport) for use with web workers.  

### Which browsers/servers are supported?
Coterminous uses ES6 so will only work natively on browsers/servers that support ES6 such as Chrome, Firefox, and Node 6.  It does use webpack to consolidate the published version into a single file though so you don't need to worry about module support.  If you want to use Coterminous on older platforms you will need to use a transpiler such as [Babel](https://babeljs.io/) or [Traceur](https://github.com/google/traceur-compiler/wiki/Getting-Started) to convert it to ES5.