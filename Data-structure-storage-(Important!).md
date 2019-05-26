# Important!
The way we're trying to store data is through minimal firestore usage as possible (Use the least number of collections). This means that when we access this data, we'll often need to create filters for it. 

So far we'll have these collections: 
GlobalFieldsCollection - A collection to hold the needed fields to build forms on. This is structured as: 
`document: name of form` `field: 1 array of needed fields, ordered as you like`

