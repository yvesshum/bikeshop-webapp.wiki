## Alternative Spring Break @ Experimental Station

University of Michigan School of Information

#



### Bikestone Bike Works:

Airtable Reorganization and Improving Workflow



Eron Chang, Samantha Brown, and Shirley Lin





### Access Airtable and the BBW Dashboards

### The **Airtable** created by this group can be accessible here: \*[https://airtable.com/invite/l?inviteId=invwhfblesUVuTC1g&amp;inviteToken=e05df447f1b037d054dd8f5e628498abcf7cd734c4d19f15a08ea6b64396e201](https://airtable.com/invite/l?inviteId=invwhfblesUVuTC1g&amp;inviteToken=e05df447f1b037d054dd8f5e628498abcf7cd734c4d19f15a08ea6b64396e201)

### The **Staff Dashboard** is viewable here: [https://experimentalstation.org/staffdashboard](https://experimentalstation.org/staffdashboard)

### The **Youth Dashboard** is viewable here: [https://experimentalstation.org/youthdashboard](https://experimentalstation.org/youthdashboard)

### The Youth and Staff dashboards are only findable via these direct links and are not accessible via navigation on the experimental station website (even though they are hosted on this site.

###

###

### \*The link above only gives you editorial access to the Airtable. Please see Michael for Creator access.

### Problem + Interview Findings

This group was tasked by the Experimental Station&#39;s Blackstone Bicycle Works (BBW) team to develop an application to improve the workflow, efficiency, and effectiveness of the program. Although this team was unable to develop a custom application due to time and skill constraints, we were able to develop an Airtable and custom dashboard on the Experimental Station website that we believe addresses multiple pain points presented by the BBW team.

Through multiple stakeholder interviews, we were able to determine the following as primary concerns with the current system that BBW uses with their youth program.

1. Although students are able to access their work hours log on paper if they choose, the current Airtable does not allow students to view this digitally, which means youth have to ask staff in order to see where their &quot;balance&quot; is. Because youth cannot access this automatically, they may not be motivated to check their balance, see hours they need to earn to purchase new items, and see how purchasing items affect their balance.
2. Entering hours is not always completed immediately (by staff and youth) and can lead to incorrect hour totals or too much human error.
3. The current system to audit hours entered on paper in comparison to hours entered digitally is time consuming and can become backlogged.
4. Youth often leave without checking out or entering their hours/new skills
5. When a new purchase is made, hours are deducted only when the shop receives the item which can mean the youth&#39;s &quot;total hours available&quot; is backlogged
6. The skills sheet is arbitrary and youth do not always understand what skills they need to gain to move to the next apron
7. The current hour entering system is chaotic and often entered incorrectly by younger youth

###

### Necessary Application Features

Based off of interviews with various stakeholders and youth, we determined that if a custom application were built for Blackstone Bicycle Works, it should include the following features. Most importantly, the application should replicate a &quot;banking&quot; application that allows youth to learn from entering hours as currency and spending their currency in the bike shop. Even though this group could not generate an application from scratch, we thought it would be helpful for BBW to have a listing of features we heard from you that you may be able to work off of either to give to a custom software company, or to use when adding any features/edits to the airtable we&#39;ve created for you.



**Youth Access to Their Own Account**

_Note:_ **italicized and greyed-out** _sections below indicate features we could not build into the current airtable and webpage dashboard due to time constraints_

To view and/or change the following (or contain the following features

- Name
- Profile picture
- Hours spent and earned
  - In an &quot;activity&quot; format where they can see when a purchase or hour entry was made, what type of purchase or work was done, and how much it costed or how much they earned
- Total hours balance
- Demographic and registration information
  - _I.e. they can change their gender identity and contact information_
- Apron status
- Skills gained and _skills__needed to earn next apron_
  - Including detail like the skill type, date and time earned, and who the skills was approved by
  - The Black apron skills list would include a special category asking if the black apron skills test was passed and _who approved it_
- _Youth accounts should also include features to alert them:_
  - _When it is time to update contact information (every 12 weeks)_
  - _When students are entering an age where they will no longer be eligible for the program. The program is for youth up to age 19, therefore an alert should tell them when they will be no longer eligible to earn hours and that they have until the following summer to spend their earned hours._
- _This system should also integrate with Quality Bike Parts so that students can view items they can purchase as well as how many hours they will need in order to purchase it._

**Youth and/or Staff**** Can Complete the Following Actions**

- Check in and check out for attendance
  - Including the time and date, and how they will get home (for check out only)
  - A staff sign-off (who checked them in)
- Enter hours worked
  - Including type of work completed
  - Staff approval
  - Date hours were earned
  - Note: there should also be the ability to enter multiple youth for one event type (i.e. to add hours for \_\_\_ event to multiple youth at one time, for efficiency purposes)
- Subtract or cash-in hours for purchase
  - Including how many hours were used
  - Date purchase was made
  - _The option to &quot;transfer&quot; hours to another person_
  - The item&#39;s name and ID number
  - Note: this should also include the ability for staff to go in and view orders, approve them, and indicate whether or not the item was received by the youth _(and the date of receival)_
- Add a new registration
  - Including name, demographic information, date of birth, contact information, guardian name and contact information, signed liability and publicity forms, and medical information or access to their doctor if needed in an emergency
- Add new skills earned
  - Including the type, date and time earned, and who approved the skill
  - _Note: this should automatically advance youth to a new apron once enough skills have been earned, with the exception of the black apron, which would require an approved test pass before advancing_

The system should also allow for **pulling data** including demographic information, transaction history, hours used and gained log, registration times, tenure at BBW, etc. This information should be viewable both in its entirety as well as by a specified timeframe (i.e. if BBW wanted to view this by semester, by year, etc).

### Changes to Airtable

The new airtable database contains 5 main tables, including Roster, Attendance, Enter Hours, Skills, and purchase. Within each table, we created different views status that allow the staffs and kids to quickly assess information.

- **●●**** Roster**: A list of the students of one semester
  - Registration Form: New students can register the class by filling out the form online, and all their registration information will be directly send to the airtable
  - User (Youth) View: Allow students to keep track of their activity throughout the semester
    - ■■Students can see their name, current hours in total, work hours log, purchases log and skills log
  - Staff View (Just contact information): Enable staff to quickly assess students contact information in case of emergency.
    - ■■Staff can see students&#39; name, date of birth, guardian&#39;s phone number, medical info and other emergency contact info.
  - Apron Status: Allow staffs to check the list of students by their apron status. Within this view, staff can also quickly change students&#39; apron status through dragging and dropping.
    - ■■Staffs can see students&#39; apron status, name, and current hours total
  - Staff View: A card view of students&#39; all information
- **●●**** Attendance:** A students&#39; check-in/ check out log within that semester
  - Check-in/out form: This form can be finished under 15 seconds. When filling out the form, the users only have to choose type (check-in/ checkout) and the name. The check-in time field automatically shows the date and time that record was created.
- **●●**** Enter Hours:** A log of students&#39; hours earned throughout the semester
  - Enter Hours form (for students): Allow students to self report their hours earned and the staff can approve it in the airtable after student submitting the forms
  - Enter Hours form (for Staff): Staffs can also log in the hours for students. With this form, the staffs do not have to approve the data in airtable
- **●●**** Skills:** A log of students&#39; skills learned throughout the semester
  - Add Skills form (for staff): Staffs can enter students learned skills by apron types into the airtable.
- **●●**** Purchase:** A list of students&#39; purchase history
  - Purchase form: After students spend their hours on bike shop or market, they have to submit a form online and their hours spent will be deducted in the airtable

### Workflow Optimization Recommendations

Based off of our interview findings, we also recommend a few steps taken to facilitate the use of the new dashboards for both youths and staffs:

1. Designating/adding laptop or tablets in the bike shop for youth to have access to Youth&#39;s dashboard, especially for:
  1. Check in/check out
  2. Logging working hours
  3. View own hour balance/ activities
2. Form routines for staffs to check on:
  1. Working hours approval
  2. Youth purchase confirmation on deducting hours and completing POS system work orders
  3. Receiving purchase orders
3. Designate a single login and password for Airtable for all staff to use. This would be attached to any notifications sent when forms are submitted and would make upgrading on Airtable to allow more records more affordable.

**Flow (for youth)**

- Registration
  - Parents/youth fill out the [registration form](https://airtable.com/shrmg99f00s92I8Ua) online
  - New profile is created in the system
  - Staff call new youth to set up orientation
- Check in
  - Youths come and check in via designated person/laptop in the kitchen
  - Youths who has own smart device check in by the [check in/check out form](https://airtable.com/shrcLx41pllbAF0ye) through [Youth&#39;s dashboard](https://experimentalstation.org/youthdashboard)
- Learning Skills
  - Find Charlie or DJ to have them [log new skills](https://airtable.com/shraZbYvSSbJnJwZN) through [Staff&#39;s dashboard](https://experimentalstation.org/staffdashboard)
  - Youths can check their own skills/apron status on [User(Youth) View](https://airtable.com/shrMrwQh9CBLH6YFR) through the designated computer or on their own smart device
- Working in the bike shop
  - Youths log their own working hours by [Enter Hours form](https://airtable.com/shr7PchKXinZ07y1s) through the designated computer
    - ■■Alternatively, find Charlie, DJ or Rebecca to [log working hours](https://airtable.com/shro366e1coenSItg)
  - Youths can check their accumulated hours, working activities and purchase history through [User(Youth) View](https://airtable.com/shrMrwQh9CBLH6YFR)
- Check out
  - Youths check out through [check in/check out form](https://airtable.com/shrcLx41pllbAF0ye) before they leave
- Spending working hours
  - Go to the designated laptop in the bike shop
  - Order the item on Quality Bike Parts
  - Youth(with Charlie&#39;s guidance) creates a work order on the POS system
  - Youth submit a [purchase form](https://airtable.com/shrDB57OmaCW3156J) from [Youth&#39;s dashboard](https://experimentalstation.org/youthdashboard) to complete the order(hours would be deducted at the point of ordering)

**Flow (for staff)**

- Registration
  - Staff receives email notification from Airtable when new youth signs up
  - Staff approves registration and call new youth to set up orientation
- Check in
  - Assign a designated person and laptop in the kitchen for kids to check in
  - Help youths check in when they first arrive
- Youth learning skills
  - Teach/monitor youths while they learn skills in the bike shop
  - [Log new skills](https://airtable.com/shraZbYvSSbJnJwZN) for youths through [Staff&#39;s dashboard](https://experimentalstation.org/staffdashboard)
- Working in the bike shop
  - Assign a designated person and laptop in the bike shop
  - Check the [working hours sheet](https://airtable.com/shrm3p3RXlbmC2TnE) daily to approve working hours
- Check out
  - Designate person and laptop for kids to check out
- Youth spending working hours
  - Monitor/guide youths when they make purchase
  - Make sure youths complete the [purchase form](https://airtable.com/shrDB57OmaCW3156J) after ordering
  - Charlie checks &quot;received&quot; after receiving orders on the [purchase sheet](https://airtable.com/shrLRbBnlmcrwmBHo)