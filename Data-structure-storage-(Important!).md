# Important!
The way we're trying to store data is through minimal firestore usage as possible (Use the least number of collections). This means that when we access this data, we'll often need to create filters for it. But then features that are frequently used should have an extra collection, such that we don't have to filter massive amounts of data every time 

## So far we'll have these collections: 
**GlobalFieldsCollection** - A collection to hold the needed fields to build forms on. 

**GlobalYouthProfile** - A collection to hold the profiles of all students

**GlobalPendingOrders** - A collection to hold all item orders 

**GlobalPendingHours** - A collection of hour log requests to be approved 

## Detail specifications: 
### **GlobalFieldsCollection**
* Each document name is the name of the form
* Each document has 2 fields (called `optional` and `required`), of type `array`, holding `Strings` of fields 
* e.g. GlobalFieldsCollection -> Youth Order Form -> optional ["Notes"], required["YouthID", "First Name", "Last Name"]

### **GlobalYouthProfile** 
* Each document name is a unique ID (Try to make this an increment from the most recent value) 
* Each document has various fields necessary for a profile e.g. First Name, Last Name, DOB, Current hours, Active semesters, Work Log, Order Log, attendance etc.
* e.g. GlobalYouthProfile -> 10001 -> First Name: "Yves", Last Name: "Shum", Active Semesters: ["S 19", "W 19"] etc.
* Work Log should be a collection within the youth's document, where work log holds documents labelled by ISO date and fields corresponding to hours worked per category. Please take a look at GlobalYouthProfile->10001->Work Log->2019-05-27T07:15:43.902Z if you're confused. 
* Order Log is the similar, where it is a collection within the youth's document. Each document in Order Log is labelled with the ISO date, with inner fields representing an order event(Item Cost, Item Name, Notes). Please take a look at GlobalYouthProfile->10001->Order Log->2019-05-27T07:15:43.902Z if you're confused. 
* Attendance is stored as a field array, each element is a session 


### **GlobalPendingOrders**
* Each document ID is a javascript timestamp stored in ISO format e.g. 2019-05-27T01:59:19.945Z (This is in UTC). 
    * To obtain current date just do `var d = new Date()`, then convert it to an ISO string `d = d.toISOString()` for firestore storage
    * To display ISO date in current browser's timezone, do `d = new Date(d)`. 
* Each document will store a set of fields and data, corresponding to GlobalFieldsCollection->Youth Order Form 
* Statuses are as follows: (Pending/Approved/Complete), pending is the default when an order is created (funds are moved from `Current Hours` to `Pending Hours`, approved is when the staff acknowledges the order (funds are removed from `Pending Hours`, and complete is just to let people know that the youth has received the item) 

### ** GlobalPendingHorus** 
* Each document ID is a ISO timestamp similar to GlobalPendingOrders
* Each document will store documents labeled by ISO time stamp. There will be 5 fields corresponding to the 4 categories of approved work + Youth ID. Please take a look at GlobalPendingHours-> 2019-05-27T07:15:43.902Z if you're confused. 

## Notes: 
* As you can see, going between GlobalYouthProfile and GlobalPendingHours/Orders is a bit of a hassle, and will require a little bit of data restructuring. But this is fine.
* Example of hour logging 
    * Youth signs in 
