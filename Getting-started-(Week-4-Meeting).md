# Aims of this meeting: 
1. Get started with our development environment 
2. Attempt to build mock-up elements to learn firebase and javascript and html w/ css 

# Getting started! 

I'll assume that everyone is using a UNIX machine for the following instructions (I have no clue how to use windows command prompt)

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
* Return to your browser and refresh the page so it gets the new .html "code"
* No need to restart `firebase serve` every time you edit, just leave it running in the background 
### Note: 
* Do not use `firebase deploy`, well at least not for now.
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
``` 
<!DOCTYPE html>
<html>
  <head> 
  </head>

  <body>
  </body>

</html>
```