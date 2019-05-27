# Important!
The way we're trying to store data is through minimal firestore usage as possible (Use the least number of collections). This means that when we access this data, we'll often need to create filters for it. 

## So far we'll have these collections: 
**GlobalFieldsCollection** - A collection to hold the needed fields to build forms on. 

**GlobalYouthProfile** - A collection to hold the profiles of all students

**GlobalOrders** - A collection to hold _all_ item orders

## Detail specifications: 
### **GlobalFieldsCollection**
* Each document name is the name of the form
* Each document has 2 fields (called `optional` and `required`), of type `array`, holding `Strings` of fields 
* e.g. GlobalFieldsCollection -> Youth Order Form -> optional ["Notes"], required["YouthID", "First Name", "Last Name"]

### **GlobalYouthProfile** 
* Each document name is a unique ID (Try to make this an increment from the most recent value) 
* Each document has various fields necessary for a profile e.g. First Name, Last Name, DOB, Current hours, Active semesters etc.
* e.g. GlobalYouthProfile -> 10001 -> First Name: "Yves", Last Name: "Shum", Active Semesters: ["S 19", "W 19"] etc.

### **GlobalOrders**
* Each document ID is a javascript timestamp stored in ISO format e.g. 2019-05-27T01:59:19.945Z (This is in UTC). 
    * To obtain current date just do `var d = new Date()`, then convert it to an ISO string `d = d.toISOString()` for firestore storage
    * To display ISO date in current browser's timezone, do `d = new Date(d)`. 
* Each document will store a set of fields and data, corresponding to GlobalFieldsCollection->Youth Order Form 

## Notes: 
* Work log will appear under GlobalYouthProfile 
