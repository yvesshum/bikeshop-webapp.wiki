# Important!
The way we're trying to store data is through minimal firestore usage as possible (Use the least number of collections). This means that when we access this data, we'll often need to create filters for it. 

## So far we'll have these collections: 
**GlobalFieldsCollection** - A collection to hold the needed fields to build forms on. 

**GlobalYouthProfile** - A collection to hold the profiles of all students

**Current Active Youth** - A collection to hold a list of current active IDs (e.g. a list of IDs active for Summer 19), this is for faster lookup, where we don't have to filter all records every time 

## Detail specifications: 
### **GlobalFieldsCollection**
* Each document name is the name of the form
* Each document has 2 fields (called `optional` and `required`), of type `array`, holding `Strings` of fields 
* e.g. GlobalFieldsCollection -> Youth Order Form -> optional ["Notes], required["YouthID", "First Name", "Last Name"]

### **GlobalYouthProfile** 
* Each 