Spencer and Yves had a discussion with Experimental Station and Blackstone Bike Works leaders on May 17, 2019, which gave us increased knowledge about some of the details of this project.

### How hours work
- The students can come and spend time at the shop after school, but only certain activities count towards their balance of hours that they can use as currency
- We need to track how many hours they spend doing each type of activity
- Current categories are:
  - Class
  - Bike ride
  - Shop support
  - Friday electives
- This list might change

### How skills/aprons work
- Students can gain many different formal skills. There's a colored apron ranking system like the colored belts in karate. Each apron has certain skill requirements that must be met before a student can "apron up" to that level.
- The skills and apron requirements are being redone. The final list of skills and requirements and won't be finalized until hopefully mid-June. However, the general system is known so we can set that up now.
- There are 4 skill categories: business, mechanics, cycling, and advocacy/safety
- Until apron requirements are fully defined, "aproning up" will be a manual process
  - Some requirements may be adjustable on a student-by-student basis (based on abilities and other situations), so a fully automated "apron up" system may not be feasible

### Long term usage
- There is a new session or class for each school year and for summer
- Need to mark which students are participating in each session
- exporting data, getting rid of old inactive data 
- tenure system (based on registration date or something else?), This this a multiplier to their hours earned 
- querying and data export. They'll need to prepare data for grants, but those requirements change so there should be a way to query data. 

## Student page:
- Registration page
- Check-in
  - Select name and submit
  - For tracking attendance only
  - Include timestamp
- Check-out & log hours
  - Select name, record number of hours for each category, submit
  - Logged hours go into a pending queue. A staff member must approve the hours before they are added to the students' accounts
- Order request form
  - Select name, item, submit
  - Hours are removed from their account when they make the order
  - Those hours are put into a pending orders queue. A staff member must mark these off as received once the orders come in
- See basic student information
  - Name, number of hours in their account, pending logged hours and pending purchase hours
  - Students will be able to look up other students' hours, but for now that's not a big deal and it's too much to have the kids remember passwords
  - Require them to select their name before they see the hours (currently they just see a big table of hours, so everyone knows the balance of the people at the top of the list)
  - **This page should resemble a banking app, with available balance and pending transactions. They want the kids to learn real-life financial skills**
- Students can't edit their own personal information, must ask staff to do that for them
- This page will likely be locked with a common student password for security reasons
  - We don't want random people to get our firebase credentials

## Staff page:
- Approve logged hours
- Mark that shipments have arrived
  - Or haven't, in which case hours would be returned to the student's account
- See brief student info (same as what the students see on their page)
- See complete student info (including contact and personal information)
- See aggregate info about the session
  - Total hours, hours by category, attendance, number of each apron, people who aproned up
  - Perhaps filter by gender or other personal information
- Give kids skills
  - Be able to select multiple students and multiple skills, and have all of the skills added to each student
- Change students' apron levels
- Change students' personal information
- Add new skills to the list
- Create new session, add students to sessions
- This page will be Squarespace locked with a shared staff password