# Async

Async means asynchronous, or "happening at the same time". 

In Javascript, code that is within a script runs simultaneously and continuous. 

For example, say we have a function to get data from the database and one to display it i.e. `getFields()` and `displayFields()`. `getFields()` makes a database call to grab the data over the internet, a somewhat slow process. 

Take a look at the following code: 
```javascript
displayFields() { 
    var fields = getFields();
    console.log(fields);
}
```
This code would log an empty variable, as it doesn't wait for getFields to be completed before moving on to log it. This is a huge problem.

Let's see how this is solved when we make Firestore calls 
```javascript
docRef.get().then(function(doc) {
                    console.log("Document data:", doc.data());
            });
```

Notice how there is a `then()` code. `then()` takes in a resolved `Promise` sent by Firebase, and sends it into its argument (the `function(doc){}` block) for instructions. 

A `Promise` is exactly what you think it is. The firebase promises to send a value to our javascript code. When this promise is fulfilled or `resolved`, `then` we do something to it. 

So what's being done here is that instead of logging the `get()` function to a variable, we pipe it forwards, where the `.then()` command waits for `docRef.get()` to `resolve` its `Promise`. 

This is all good and all, but think about what happens when we have to make multiple sequential database calls and wait for multiple promises? 
```javascript
docRef.get().then(function(doc) {
                    var data1 = doc;
                    docRef2.get().then(function(doc2){
                        var data2 = doc2;
                        docRef3.get().then({you get the idea})
                    }
            });
```

