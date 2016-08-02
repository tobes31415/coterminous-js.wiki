Here is how types are resolved

### Primitives: Object, Number, Boolean, String, Function  
typeof actual == Expected

###Array  
Array.isArray(actual)

###Date
actual: object  
actual.getTime: function

###RegExp
actual: object   
actual.test: function  
actual.exec: function  
actual.source: string  
actual.flags: string

###Promise  
actual: object   
actual.then: function

###Subscription  
actual: object  
actual.subscribe: function  
actual.ubsubscribe: function  
