* Deployment is on experimentalstation.org
* Development is on experimentalstation.squarespace.org (So far only Spencer and I have access) 
* Even though we're using squarespace, we'll program our own elements, since square space elements are not very customizable, and the inbuilt components can't really interact with firebase
* Structure of the webapp 
    1. 

* Protection of staff websites 
  * If using square space: 
    * Square Space page protect password 
  * If not: 
    * Have a separate firebase account for staff, where page for staff won't load if they're not signed in as a staff account 

* User flow 
  1. No data flow, each user will have to select their names every time they'd like to do something
    * Querying for a name list every time would be annoying and wastes resources, but this could be solved through browser cache-ing
    * This is better to prevent mistakes from being made. Youth will not accidentally sign in as a different person, where they have forgotten to select their name at first 
  2. Data is kept in browser, each user will first select their name once, then access what they would like to do 
    * Uses client-side storage, more efficient towards firestore 
    * Youth may make mistakes and forget that the current session is not theirs, but the previous person that was using the laptop 
  * In conclusion, it seems like 1. is better. User friedliness > efficiency. Plus we can look into web browser caching for the list of names 

* Do we need to use an external hosting system? 
  * Do we need to transfer information from one window to another? - URL variables, possible on Squarespace 
  * Do we have enough bandwidth to use with firebase hosting? - Yes 10GB/month is sufficient given that we don't need to transfer images or anything like that 
  * Is Squarespace development annoying enough to use an external system for development? - Probably 
  * Does VueJS work with squarespace? - Yes 
  * CSS/styling? - Seems nicer with a separate app, s.t. we don't have to follow their squarespace theme
  * I don't think we'd run into any bandwidth issues. For the sake of easier development it may make sense to use a separate app to do things. 
  * Is the learning curve with vue worth it? Or should we just stick to normal JS + some packages like tabulator, jquery etc. + bootstrap (This depends on the team)
  * It may be beneficial to learn vue as a skill from techteam