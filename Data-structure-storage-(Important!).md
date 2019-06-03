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
* Each document name is a unique ID (let firestore auto-id generate this) 
* Each document has various fields necessary for a profile e.g. First Name, Last Name, DOB, Current hours, Pending Hours,  Active semesters, Work Log, Order Log, Last Sign-In etc.
* e.g. GlobalYouthProfile -> 10001 -> First Name: "Yves", Last Name: "Shum", Active Semesters: ["S 19", "W 19"] etc.
* Work Log should be a collection within the youth's document, where work log holds documents labeled by ISO date and fields corresponding to hours worked per category. Please take a look at GlobalYouthProfile->10001->Work Log->2019-05-27T07:15:43.902Z if you're confused. 
* Order Log is similar - it is a collection within the youth's document. Each document in Order Log is labeled with the ISO date, with inner fields representing an order event(Item Cost, Item Name, Notes). Please take a look at GlobalYouthProfile->10001->Order Log->2019-05-27T07:15:43.902Z if you're confused. 
* Last Sign-In is the ISO date of their most recent check-in.
* ActivePeriods is an array of active periods, this is used for server-side querying and for reference as a flagger to see if a volunteer is active for a certain period. 


### **GlobalPendingOrders**
* Each document ID is a javascript timestamp stored in ISO format e.g. 2019-05-27T01:59:19.945Z (This is in UTC). 
    * To obtain current date just do `var d = new Date()`, then convert it to an ISO string `d = d.toISOString()` for firestore storage
    * To display ISO date in current browser's timezone, do `d = new Date(d)`. 
* Each document will store a set of fields and data, corresponding to GlobalFieldsCollection->Youth Order Form 
* Statuses are as follows: (Pending/Approved/Complete), pending is the default when an order is created (funds are moved from `Current Hours` to `Pending Hours`, approved is when the staff acknowledges the order (funds are removed from `Pending Hours`, and complete is just to let people know that the youth has received the item) 

### GlobalPendingHours
* Each document ID is an ISO timestamp and Last Sign-In time from GlobalYouthProfile e.g. 2019-05-27T07:15:43.902Z-2019-05-27T10:15:43.902Z
* Each of these documents will have 5 fields corresponding to the 4 categories of approved work + Youth ID. Please take a look at GlobalPendingHours-> 2019-05-27T07:15:43.902Z if you're confused. 

## Notes: 
* As you can see, going between GlobalYouthProfile and GlobalPendingHours/Orders is a bit of a hassle, and will require a little bit of data restructuring. But this is fine.
* Example flow of hour logging 
    1. Youth signs in, selects name/ID and submits -> `Last Sign-In` in `GlobalYouthProfile->ID` gets updated to current browser timestamp 
    2. Youth signs out, selects name/ID and fills in categorical work hours -> `GlobalPendingHours` adds a new document with the time stamps, with data as ID + categorical work hours -> The sum of these hours are added into `GlobalYouthProfile's` pending hours 
   3. Staff sees `GlobalPendingHours`, approves the hours -> corresponding data from `GlobalPendingHours` gets restructured, and is sent to the `GlobalYouthProfile`'s `work log`->same entry from `GlobalPendingHours` is deleted -> `GlobalYouthProfile`'s `Pending Hours` is subtracted, and is added to `Current Hours` 


