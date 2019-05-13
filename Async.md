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
This is absolutely disgusting. So we introduce a new concept: Async/Await 

Please read this link https://javascript.info/async-await, just skim through enough to understand what the code in Inventory is doing. 

Once you've done that, consider this example in the inventory code.
```javascript
async getInventory() {
        var snapshot = await this.ref.get();
        var data = this.formatCollection(snapshot);
        return new Promise(resolve => {
            resolve(data);
        })
    }

async makeTable() {
        var input = await this.getInventory();

        var col = await this.getColumns();
        var table = new Tabulator("#" + this.id, {
            data: input,
            layout: "fitColumns",
            columns: col,
            pagination: "local",
            paginationSize: "10",
            selectable: false,
            addRowPos: "top",
        });
    }
```

Note that these are `methods` within a `class` so we don't write `async function` in front of every function but instead just `async`. Also, see that we used `this.ref` since we've already established the firebase ref in the constructor.

Now let's break this code down line by line.

First consider the function `async getInventory()`

```javascript
var snapshot = await this.ref.get();
``` 
This line waits for firebase to resolve its promise. It will halt all code beneath it (within the function obviously) until the `await` command is done, and assign what it got back as a variable `snapshot`


```javascript 
var data = this.formatCollection(snapshot);
```
Nothing asynchronously special about this line, just reformatting the data to be nicer.

```javascript
return new Promise(resolve => {
            resolve(data);
        })
```
Now this line is how we do a return statement in a `async function`. As the link suggests, an `async function` only returns Promises, though this Promise can contain whatever you want :). We can't just return the data itself, we must wrap it in a `Promise` to let JS know that we're resolving the Promise.

Now that we have a framework to get data that is asynchronously friendly, we can then use this data. 

Now the `async` aspect of `makeTable()` lies in this line: 
```javascript 
var input = await this.getInventory();
var col = this.getColumns(); 
```
Similar to `var snapshot = await this.ref.get();`, we have to use the await command to make sure the rest of the code halts before we get this data. 

Afterward, we can just use the data normally as in 
```javascript 
var table = new Tabulator("#" + this.id, {
            data: input,
            layout: "fitColumns",
            columns: col,
            pagination: "local",
            paginationSize: "10",
            selectable: false,
            addRowPos: "top",
        });
```
