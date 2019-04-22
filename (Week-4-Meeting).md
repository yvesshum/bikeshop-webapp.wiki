# Aims of this meeting: 
1. Get started with our development environment 
2. Attempt to build mock-up elements to learn firebase and javascript and html w/ css 


# Getting started! 

I'll assume that everyone is using a UNIX machine for the following instructions (I have no clue how to use windows...)

## Set up
* Start by installing node js (We just want `npm`, if you already have `npm` then skip this step) 
    * https://nodejs.org/en/
    * Download latest version
    * Run package installer 
    * Verify that node has installed by running `node -v`
* If you haven't already, git clone the repository `https://github.com/yvesshum/bikeshop-webapp`
* You should've all received a firebase invite, sent to your uchicago emails, if not stop here and send me a message 
* Install firebase-cli (`https://firebase.google.com/docs/cli/` or follow the instructions below)
    * run `npm install -g firebase-tools`
    * run `firebase login`, follow instructions on terminal, sign in with ur uchciago email
    * run `firebase list` to verify that you've signed in, you should see a list of firebase projects, and bikeshop should be one of them
* `cd` into the `bikeshop-webapp` file that you've cloned 
* run `firebase serve` to start hosting your files locally, you should get a message that says `hosting: Serving hosting files from: public` and `hosting: Local server: http://localhost:5000` or some other port number other than 5000
* Go to any browser on your laptop, type in `http://localhost:5000' (or any other port number that was displayed above), you should see the demo page I presented on our first meeting 

## Editing 
You can now edit the .html page under `bikeshop-webapp/public/index.html'
* Use any text editor you want, I prefer webstorm/atom 
    * Uni students get free webstorm licenses for a year (this can be renewed if you show evidence of your student status next year I think) 
* Edit away, save
    * If you are unfamiliar with html and JS, I suggest reading [this](https://www.w3schools.com/html/html_intro.asp) and [that](https://www.w3schools.com/js/js_intro.asp). We'll build up more JS knowledge along the way 
* Return to your browser and refresh the page so it gets the new .html "code"
* No need to restart `firebase serve` every time you edit, just leave it running in the background 
### Note: 
* Do not use `firebase deploy`, well at least not for now
* You shouldn't have to change the firebase config variable

# Let's try to build something
## Firestore configuration
* Since we have many people trying to use a database, let's do some setup to make sure no one edits someone else's data 
* To learn about Firestore, let's assign ourselves a **collection** to mess around with 
    * Go to firebase console `console.firebase.google.com` 
    * Click on **Database** under Develop
    * Click on **Cloud Firestore** 
    * Click on the blue **Add collection** button 
    * Type your name for **Collection ID** 
    * Type anything in **Document ID** e.g. "Person" (**Document ID** is a _record_ of a _collection_ i.e. a patient record of a collection of patients)
    * Make up some fields that you like e.g. "Name", "Age" 
    * Save 
    * You should see a data entry pop up  
* Next we want to first setup a blank html page to start coding in 
    * Create a new .html file and insert the following code, this is typical html boilerplate 
```html
<!DOCTYPE html>
<html>
  <head> 
  </head>

  <body>
     <h1 id = "h1ID">placeholder text</h1>
  </body>

</html>
```
* We want to initialize our html's connection to Firebase, so we run the following scripts in the `<head>` tag

```html
<!DOCTYPE html>
<html>
  <head> 
    <script src="https://www.gstatic.com/firebasejs/5.9.3/firebase.js"></script>
        <script src="https://www.gstatic.com/firebasejs/5.9.3/firebase-firestore.js"></script>
        <script>
            // Initialize Firebase, this is always necessary
            var config = {
                apiKey: "AIzaSyA39Jp3rVTwBrn__rkjbAFp2EZalfZVHYs",
                authDomain: "bikeshoptesting-9e034.firebaseapp.com",
                databaseURL: "https://bikeshoptesting-9e034.firebaseio.com",
                projectId: "bikeshoptesting-9e034",
                storageBucket: "bikeshoptesting-9e034.appspot.com",
                messagingSenderId: "50618401035"
            };
            firebase.initializeApp(config);
        </script>
  </head>

  <body>
    <h1 id = "h1ID">placeholder text</h1>
  </body>

</html>
```
* Refresh the page, you should see a line of text that says "placeholder text"!
* Now let's try to read data from Firestore, add a pair of `<script>` tags below, as shown in the following code 
```html
<!DOCTYPE html>
<html>
  <head> 
    <script src="https://www.gstatic.com/firebasejs/5.9.3/firebase.js"></script>
        <script src="https://www.gstatic.com/firebasejs/5.9.3/firebase-firestore.js"></script>
        <script>
            // Initialize Firebase, this is always necessary
            var config = {
                apiKey: "AIzaSyA39Jp3rVTwBrn__rkjbAFp2EZalfZVHYs",
                authDomain: "bikeshoptesting-9e034.firebaseapp.com",
                databaseURL: "https://bikeshoptesting-9e034.firebaseio.com",
                projectId: "bikeshoptesting-9e034",
                storageBucket: "bikeshoptesting-9e034.appspot.com",
                messagingSenderId: "50618401035"
            };
            firebase.initializeApp(config);
        </script>
  </head>

  <body>
    <h1 id = "h1ID">placeholder text</h1>
  </body>
  <script>
    var db = firebase.firestore(); 
    docRef = db.collection("<your collection's name here>").doc("<your document's name here>"); 
    docRef.get().then((doc) => {
      console.log(doc.data());
    });
  </script> 

</html>
```
* Refresh the page and see that everything should more or less work
* Since we called `console.log(doc.data())`, we should check the console for what it returned (`console.log` is kinda like print)
    * (If you were using Chrome)right click on the webpage and click "inspect" --> "Console" (on the top bar of the inspect window that popped up)
    * Don't fret about the errors for now 
    * You should see it return an item `Document data: Object', click to expand it (Note: If this isn't appearing double check your code or seek help), you should see the item you retrieved from Firestore 
* Head over back to Firestore, where you created your collection, try editing the data that you retrieved i.e. change the value of the field to something else 
* Go back to your webpage console and see if any magic happened 
* Note that the value did not update, try refreshing the page while keeping your console up
    * You should see the new data now!
    * The data did not update in real time because we only did a _1-time_ call to Firestore asking for data _once_ 
    * In order to make this update in real time, we need to add an event listener. 
* Insert the following code in a new `<script></script>` tag as shown below: 
```html
<!DOCTYPE html>
<html>
  <head> 
    <script src="https://www.gstatic.com/firebasejs/5.9.3/firebase.js"></script>
        <script src="https://www.gstatic.com/firebasejs/5.9.3/firebase-firestore.js"></script>
        <script>
            // Initialize Firebase, this is always necessary
            var config = {
                apiKey: "AIzaSyA39Jp3rVTwBrn__rkjbAFp2EZalfZVHYs",
                authDomain: "bikeshoptesting-9e034.firebaseapp.com",
                databaseURL: "https://bikeshoptesting-9e034.firebaseio.com",
                projectId: "bikeshoptesting-9e034",
                storageBucket: "bikeshoptesting-9e034.appspot.com",
                messagingSenderId: "50618401035"
            };
            firebase.initializeApp(config);
        </script>
  </head>

  <body>
    <h1 id = "h1ID">placeholder text</h1>
  </body>
  <script>
    var db = firebase.firestore(); 
    docRef = db.collection("<your collection's name here>").doc("<your document's name here>"); 
    docRef.get().then((doc) => {
      console.log(doc.data());
    });
  </script> 

  <script>
    var db = firebase.firestore();
        docRef = db.collection("<your collection's name here>").doc("<your document's name here>")
            .onSnapshot({
            // Listen for document changes (metadata is just non local changes in data in this case) 
            includeMetadataChanges: true 
        }, function(doc) {
            console.log('new val: ', doc.data())
        });
  </script>

</html>
```
* Save and reload the page, then change the data on Firestore and you should see magic happen!
* So far I've shown you how to read data, though writing data is also important. Check out the [link](https://cloud.google.com/firestore/docs/manage-data/add-data) to see how adding data is done. 

# Some stuff we can do?
## I am the header of Task 1
* Attempt to add data to your collection in Firestore. (You don't have to make a visual interface _yet_ for this i.e. using html and buttons and textfields, just code this in pure javascript) 
    * Note that there's a difference between adding and updating data. Make sure you read the documentation carefully to avoid overwriting data when you don't want to. 

## Task 2
* You've seen in Week 3's meeting how to display a text element's (i.e. `<h1>`) value. Try doing something similar to our `<h1 id = "h1ID">placeholder text</h1>`, where the text element updates when there is a change in Firestore value. Hint: we've already written the framework to detect changes, just figure out how to change html elements through Javascript

## Task 3
* Now make the visual interface for Task 1, check out the code in index.html if you're stuck. The visual interface should look like a submission form, with text areas and a button to submit. 
    * Check out how I programmed the submit button to have an event listener to trigger a submission action in index.html
## Task 4
* Investigate ways to display a record of data. Since we have many fields (let's assume there are 5 fields), we want to figure out a cool way to display this data. Be creative! 