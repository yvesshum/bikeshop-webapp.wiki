# Important!
The way we're trying to store data is through minimal firestore usage as possible (Use the least number of collections). This means that when we access this data, we'll often need to create filters for it. 

## So far we'll have these collections: 
**GlobalFieldsCollection** - A collection to hold the needed fields to build forms on. 

**GlobalYouthProfile** - A collection to hold the profiles of all students

## Detail specifications: 
### **GlobalFieldsCollection**
* Each document name is the name of the form
* Each document has 2 fields (called `optional` and `required`), of type `array`, holding `Strings` of fields 
* e.g. GlobalFieldsCollection -> Youth Order Form -> optional ["Notes], required["YouthID", "First Name", "Last Name"]

### **GlobalYouthProfile** 
* Each document name is a unique ID
* Each document has various fields necessary for a profile e.g. First Name, Last Name, DOB, Current hours, Active semesters etc.
* e.g. GlobalYouthProfile -> 10001 -> First Name: "Yves", Last Name: "Shum", Active Semesters: ["S 19", "W 19"] etc.

## Notes: 
* 