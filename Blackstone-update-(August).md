## Administrative Things:
- Change Youth ID to numbers instead of random hash strings, i.e. 10001, 10002 etc. (I guess we can store the most recent ID number in realtime database, and increment it from there
  - `RegisterNewYouth` should have a realtime database listener to obtain the next ID and 
- Periods are done in 3 semesters: Fall, Spring, Summer
  - Spring 19, Summer 19, Fall 19
- New Youth are registered by parents, which is then fed to an approval system before being entered in Global Youth Profile
  - We'll need to create a form for that, either on square space or at the log in screen
  - We can repurpose `RegisterNewYouth` for this, but instead of creating a `Youth Profile`, it adds an entry to `GlobalYouthRegistration`
  - `GlobalYouthRegistration` has documents with the period name i.e. `Fall 19`, which has a collection of applications.
- Youth that are continuing on next semester fill out a returning application form
  - This form will populate GlobalYouthRegistration, 
- Firebase pricing is very ideal!
- All Hours should have 2dp, just like real currency!

## Youth Profile things:
- Youth Profile should be able to see a breakdown of which hours are from which category (This can be retrieved from Work Log)
- Youth PRofile should be able to see their Work Log, Transfer Log, Order Log by active period
- Search bar might need to take care of accents in names e.g. Yvés
- Youth Profile should see the skills table and have a tickbox next to each skill, as a record of what skills they have

## Hour Logging and Skills:
- Apron skills are not the same as Hour Logging Categories.
- Hour Logging Categories so far (We'll need to make this editable): 1) Bike Riding / Cycling 2) Shop Support 3) Class 4) Elective 5) Misc
- Apron Colors: Grey -> Green -> Red -> Purple -> Black
- Hour Logging will have their hours rounded to the nearest 0.5 hours
## Querying (This is to be done at a later date, but we need to design our stuff to be compatible with this):
- Average attendance by day
- Total Hours Spent per semester
- Total Hours Earned per semester
- Hour breakdown in Total Hours Earned, i.e. how much was earned in each category
- How many apron upgrades did people get this semester
- Cumulative view on all hour logs for all youth this semester, including totals in each categories