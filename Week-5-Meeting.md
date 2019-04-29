Hi all, welcome back!

Now that you all have a basic understanding of how html, javascript, and firebase work, we should try to research on how to make certain items or "components" 

Here is a list of items that we would want to build: 
1. A form to capture data from a list of fields, and create a new record from it
    * Since we want to have the form fields to be updatable, we're gonna store a list of these fields in our database, then create the data capture form from these fields. 
    * There should be a new _collection_ in firebase **Global** and a _document_ **New Volunteer Fields**. 
    * Write a script to get the fields from this document, and generate an html form for data capture 
    * This form should have a submit button at the bottom, which sends the data to the firestore *collection* **Data**, as a new document (leave the document name blank for it to auto-generate an ID) 
    * Some of these links should help 
    * https://firebase.google.com/docs/firestore/query-data/get-data
    * https://www.codereadability.com/constructing-html-with-templates/ 
         * Note: to use jQuery you should include it in the header like this: 
         ```
          <head>
            some other firebase header stuff that belongs here
            <script src="jquery-3.3.1.min.js"></script>
          </head>```

2. A component to fetch and display a particular record (with an unknown number of fields, could be a really long form)
3. An interface to delete a record from a collection, or an entire collection (This will probably show all records/collections, and prompt the user for what to delete) 
4. An interface to update a record
5. A way to select the record that you want to display, update, or delete
6. A way to view certain fields for all the records (this would potentially be part of a staff dashboard for some basic data analysis)