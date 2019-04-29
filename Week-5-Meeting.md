Hi all, welcome back :)!

--------------- 
As you're reading this I'm about to/I have show(n) you how to use our client's square space page. You can explore their website's default HTML tags like h1 and p, to see how they look and play around with CSS. 
Some of these links may help with css styling 
https://www.quora.com/How-do-I-embed-CSS-in-HTML
https://www.w3schools.com/css/css_positioning.asp
https://www.w3schools.com/css/css_syntax.asp 

We don't really have a set design scheme, but just try and follow the squarespace site's design.

Don't worry too much about design, for now, the most important part is to first get things to work. 


--------------------



Now that you all have a basic understanding of how HTML, javascript, and firebase work, we should try to research on how to make certain items or "components". 

Here is a list of items that we would want to build: 
1. A form to capture data from a list of fields, and create a new record from it
    * Since we want to have the form fields to be updatable, we're gonna store a list of these fields in our database, then create the data capture form from these fields. 
    * There should be a new _collection_ in firebase **Global** and a _document_ **New Volunteer Fields**. 
    * Write a script to get the fields from this document, and generate an html form for data capture 
    * This form should have a submit button at the bottom, which sends the data to the firestore *collection* **Data**, as a new document (leave the document name blank for it to auto-generate an ID) 
    * Please discuss amongst yourselves how all of this should look like 
    * Some of these links should help 
    * https://firebase.google.com/docs/firestore/query-data/get-data
    * https://firebase.google.com/docs/firestore/manage-data/add-data
    * https://www.codereadability.com/constructing-html-with-templates/ 
         * Note: to use jQuery you should include it in the header like this: 
         ```
          <head>
            some other firebase header stuff that belongs here
            <script src="jquery-3.3.1.min.js"></script>
          </head>```

2. A component to fetch and display a particular record (with an unknown number of fields, could be a really long form)
    * So since a volunteer's record can be lengthened (i.e. having more fields added like "home address" for example), we need a way to display this data (building the html display from javascript) 
    * This is similar to the task 1, though please discuss amongst yourselves what's the best way to display it.  
    * You'll need to Make up some fake data in the **Data** collection, using the fields from **Global** -> **New Volunteer fields**
    * Some of these links may help: 
    * https://firebase.google.com/docs/firestore/query-data/get-data
    * https://stackoverflow.com/questions/8749236/create-table-with-jquery-append
    * https://www.codereadability.com/constructing-html-with-templates/ 
         * Note: to use jQuery you should include it in the header like this: 
         ```
          <head>
            some other firebase header stuff that belongs here
            <script src="jquery-3.3.1.min.js"></script>
          </head>```

3. An interface to delete a record from a collection, or an entire collection (This will probably show all records/collections, and prompt the user for what to delete) 
    * Make up some fake data in the **Data** collection, using the fields from **Global** -> **New Volunteer fields**
    * So we have a list of documents in our **Data**, we want a way to quickly display some elements (build a quick table using jQuery)
    * Displaying just ID and First/Last name will be fine for each document. We also want a way for the user to select which record to delete and then delete it off firestore
    * Note: When testing this, pls don't delete random data or you might delete some other group's testing data 
    * Some of these links may help: 
    * https://firebase.google.com/docs/firestore/query-data/get-data
    * https://firebase.google.com/docs/firestore/manage-data/delete-data
    * https://www.w3schools.com/js/js_array_methods.asp
    * https://stackoverflow.com/questions/8749236/create-table-with-jquery-append
    * https://www.codereadability.com/constructing-html-with-templates/ 
         * Note: to use jQuery you should include it in the header like this: 
         ```
          <head>
            some other firebase header stuff that belongs here
            <script src="jquery-3.3.1.min.js"></script>
          </head>```

4. An interface to update a record (This is a little more difficult) 
    * Given a route to a select document (i.e. you know the name of the collection and document ID), create an interface to update this record's fields
    * Think of a good way to update fields that's user friendly 
    * Some of these links should help 
    * Some of these links may help: 
    * https://firebase.google.com/docs/firestore/query-data/get-data
    * https://firebase.google.com/docs/database/web/read-and-write#update_specific_fields
    * https://www.w3schools.com/js/js_array_methods.asp
    * https://stackoverflow.com/questions/8749236/create-table-with-jquery-append
    * https://www.codereadability.com/constructing-html-with-templates/ 
         * Note: to use jQuery you should include it in the header like this: 
         ```
          <head>
            some other firebase header stuff that belongs here
            <script src="jquery-3.3.1.min.js"></script>
          </head>```
    
    

5. A way to query documents based on selected fields i.e. show all the document's name, age fields (this would potentially be part of a staff dashboard for some basic data analysis)
    * Given a list of fields, write a function that outputs the field values of each document for each given field
    * Just using console.log and outputting is fine for now
    * Firebase should have its own 
    * Some of these links may help
    * 

Maybe later 
6. A way to select the record that you want to display, update, or delete (This relies on the other parts) 
