# 2021-10-30 Teleconference using Teams
## Attended by Audry (had to leave early for another meeting), Ellie, Michael, Moriz, Tuoheng, Yijie

Discussed meeting times: MWF 8PM
Discussed project scope:
* Stakeholders
* Behaviors/Views
Discussed material preferences (who is more confident in which parts of the class material)

Assigned roles for first sprint: Michael (Product Owner), Moriz (Scrum Master)

# 2021-11-01 Teleconference using Teams
## Attended by Audry, Ellie, Michael, Moriz, Tuoheng

Discussed schedule for User Story creation
Wednesday meeting

# 2021-11-03 Teleconference using Teams
## Attended by Audry, Ellie, Michael, Moriz, Tuoheng

Discussed project structure to implement for the first sprint
Assigned points to the existing user stories
Assigned user stories to add to pivotal tracker (who created the story adds)
Designated Moriz to initialize project github for next meeting
Decided on Ruby version 2.6.6 for the project.

# 2021-11-05 Teleconference using Teams
## Attended by Audry, Ellie, Michael, Moriz, Tuoheng

Decided MVP for first sprint (CRUD complete for Student model)

TDD:
 * Michael CU
 * Tuoheng RDI

BDD:
 * Ellie CU
 * Audry RDI

Moriz will do prep work for sprint 2, setting up models and DB relations

# 2021-11-07 Teleconference using Teams
## Attended by Audry, Ellie, Michael, Moriz, Tuoheng

Addressed issues with Model
Addressed issues with MVP


# 2021-11-07 Teleconference using Teams
## Attended by Audry, Ellie, Michael, Moriz, Tuoheng

Decided Ellie next Product Owner

Decided Audry next Scrum Master

Next MVP: 
 * Nurse Student Meetings
 * Login System
 * Medication assignment


# 2021-11-10 Teleconference using Teams
## Attended by Audry, Ellie, Michael, Moriz, Tuoheng

Decided on New sprint targets 

 * Nurse Student Meetings (Ellie, Tuoheng)
 * Login System  (Moriz)
 * Data Models  (Moriz)
 * Medication assignment (Audry, Michael)

Each member assigned themselves stories for current sprint
Stories choices recorded on Pivotal Tracker. 
  
# 2021-11-12 Teleconference using Teams
## Attended by Audry, Ellie, Michael, Moriz, Tuoheng

 * Discussed on data models updates from Moriz 
   Decided that we all merge with Moriz branch and help sort out issues 
 * Disambiguated stories involving meeting and medications at the same time
   Decided to split implementation between sprints, Audry will take care of
   medication in sprint 2, Ellie will do meetings in sprint 3
 *Longer meeting planned for Sunday 8pm 

# 2021-11-14 Teleconference using Teams
## Attended by Audry, Ellie, Michael, Moriz, Tuoheng

We had a 1hr meeting with the whole team to go over stories due for Sprint. 
We disambiguated overlapping user stories, removed redundant ones and properly reassigned them. 

Summary of discussions are as follows:

Clarifications for Sprint 2 (Sunday, Nov. 14) 

 
Q1) meetings == schedules (are the same) 

 

Q2) Don’t we need a log model? that has “Meetings” model + visit log (skipped, wrong) 

Have ReportError separately from LogVisit 

Add a new log column to Meetings rather than creating a log model 

 

Q3) Are Student and Guardian able to edit account Information? 

No, only nurse can update information 

 

Q4) How are we going to verify student when they visit a nurse? 

A student will be verified with name and birthdate (à mark this user story completed) 

 

Q5) How is user account system going to work? If a nurse adds student, student and guardian need to create accounts by themselves? 

No, the plan is that those accounts will be created automatically once a nurse adds a student (with generated password) 

 

Q6) Workflow + User stories regarding to `Nurse Student Meeting` 

To keep everyone on the same page, details regarding `Nurse Student Meeting` were decided as below. Also, based on those decisions, some user stories were updated on pivotal tracker (some were deleted, created, marked as completed, and put into the icebox). 

 

View Meetings/Schedules 

 * A nurse logs in à see his/her schedule of the day which consists of “meetings” 

 * Tuoheng (TU): Nurse checks schedule  

 

Add Meeting 

 * Nurse + student + date and time + text field (what’s this meeting regarding) 

 * Ellie (SE): Nurse adds a new meeting schedule 

 

Log Visit (After each meeting, a nurse will log each visit) 

* Ellie (SE): Nurse logs visits 

 

Visit Log (View History) 

* Tuoheng (TU): Nurse views log in data range 

 

Manage Student (can add a new student, edit an existing student) 

* After updating all models that we need, it’s failing to edit an existing student 

* Ellie (SE): fix the issue and add edit guardian information  (Nurse adds guardian information to student – removing & adding guardian) 

 

Report Error 

* Audry (AU): Nurse logs wrong dose given 

* Audry (AU): Nurse logs skipped dosages 

 

 Refer Doctor 

 * Sends emails to student/guardian recommending going see a doctor 

 * Put it to the icebox for now (automated emailing feature) 

 

 

Rather than these updates and clarifications, assigned user stories on Login System and Medication assignment for our MVP remain same. 

 

Remaining work to do for the next sprint: 

* Nurse: Refer Doctor 

* Student/Guardian: View Schedules + View Visit History (next refill) 

# 2021-11-15 Teleconference using Teams
## Attended by Audry, Ellie, Michael, Moriz, Tuoheng

In continuation of yesterday's meeting, more disambiguation of user stories

Discussed on merging issues and planned on starting to merge by Wednesday.

* Moriz done with the login, more work to be done on the models 
* Ellie still working on meetings disambiguated stories with Tuoheng
* Audry still working medication logs, disambiguated stories with Ellie and Michael
* Michael still working on medications
* Tuoheng still working on meetings      

 # 2021-11-17 Teleconference using Teams
## Attended by Audry, Ellie, Michael, Moriz, Tuoheng

In continuation of previous 2 meetings, the team kept disambiguating user stories

Audry and Ellie brought issues with their stories forward and planned a work session 
later with Moriz to get some help. 
Ellie is still working on meetings 
Audry is still working on reporting med errors
Michael still working on medication 
Tuoheng still working on meetings. 

Team also decided on who was willing to work during the Break. 

Audry, Moriz, Ellie will put in a few hours during the break  

 # 2021-11-19 Teleconference using Teams
## Attended by Audry, Ellie, Michael, Moriz, Tuoheng

Team met for last meeting of the Sprint. Each member presented state of his work and what issue they faced completing it. Moriz, Audry, Tuoheng and Ellie where not able to complete their stories on time. Team discussed what features to add to the code base and what to keep as backlog. After review, Michael will merge his branch with the development branch, while Moriz, Audry, Ellie and Tuoheng will record issues they faced for the sprint summary. Audry and Moriz will take care of deployment while Michael will work on the sprint summary. Ellie and Tuoheng requested a bit more time to complete their work. Team will reassess after the break.  

 # 2021-11-29 Teleconference using Teams
## Attended by Audry, Ellie, Michael, Moriz, Tuoheng

Decided on the last PO (Michael) and Scrum Master (Moriz)

Discussed the goals for Sprint 3 and assigned the work for each member for the start of Sprint 3

Ellie: 

 * Adding meetings with searches for users.

 * Completing Nurse views

Tuoheng: 

 * Complete work from Sprint 2

Audry: 
 * Complete work from Sprint 2

 * Add Bootstrap to the project and improve visual aspects

Michael:

 * Polish work from Sprint 2

 * Administrator user stories for statistics and tracking

Moriz: 

 * Finish sad paths for validations of students

 * Add more emailing infrastructure to use as a basis.

 # 2021-12-01 Teleconference using Teams
## Attended by Audry, Ellie, Michael, Moriz, Tuoheng

Discussed process on current tasks, because of other projects there was nearly no progress.

Ellie: 

 * Adding meetings with searches for users.

 * Completing Nurse views

Tuoheng: 

 * Complete work from Sprint 2

Audry: 
 * Complete work from Sprint 2

 * Add Bootstrap to the project and improve visual aspects

Michael:

 * Polish work from Sprint 2

 * Administrator user stories for statistics and tracking

Moriz: 

 * Work on API keys for deployment

 * Guardians can see student meetings


 # 2021-12-03 Teleconference using Teams
## Attended by Audry, Ellie, Michael, Moriz, Tuoheng

Discussed process on current tasks, because of other projects there was no progress besides Moriz's section.

Ellie: 

 * Adding meetings with searches for users.

 * Completing Nurse views

Tuoheng: 

 * Complete work from Sprint 2

Audry: 
 * Complete work from Sprint 2

 * Add Bootstrap to the project and improve visual aspects

Michael:

 * Polish work from Sprint 2

 * Administrator user stories for statistics and tracking

Moriz: 

 * Work on API keys for deployment

 * Work on filtering for the different access permissions


 # 2021-12-05 Teleconference using Teams
## Attended by Audry, Ellie, Michael, Moriz, Tuoheng

We discussed progress current over the weekend.
Now that the previous projects have been completed by most of the group we are making good progress again.
We also discussed our plan for the final week of work. We determined that Wednesday will be our big assessment day to determine what will be needed to be cut in order to finish on Friday/Saturday.


Ellie: 

 * Restarting work for student selection with javascript

Tuoheng: 

 * Is adjusting tests to match development branch style

Audry: 
 * Completing medication assignment feature tests

 * Starting on bootstrap addition

Michael:

 * Starting tests for administrator features

 * Completing medication assignment tests for pull request

Moriz: 

 * Test API keys on deployed page

 * Work on filtering for the different access permissions (guardians show complete)

 # 2021-12-06 Teleconference using Teams
## Attended by Audry, Ellie, Michael, Moriz, Tuoheng

We decided as a group to discuss the Group Evaluations during the coming Wednesday meeting and to hold 2 separate meetings on Friday in order to make use of the additional time.
As a group, we managed to help Tuoheng to dispel his confusion with Rubymine so that he could verify his tests.



Ellie: 

 * Clean up testing and code for edge cases and error handling of meeting creation

Tuoheng: 

 * Continue adjusting tests to match development branch style

Audry: 
 * Completing medication assignment feature tests

 * Starting on bootstrap addition

Michael:

 * Starting tests for administrator features

 * Completing medication assignment tests for pull request

Moriz: 

 * Test API keys on deployed page

 * Work on filtering for the different access permissions (guardians show complete)

 # 2021-12-08 Teleconference using Teams
## Attended by Audry (had to leave early), Ellie, Michael, Moriz, Tuoheng

Because of scheduling issues, we decided to postpone the group evaluation discussion until Friday. We scheduled 2 meetings for Friday. One before the quiz at 11:30am and one large one at 4pm.
As a group, we managed to help Tuoheng solve another issue Rubymine which was blocking the tests from running.
Because of environment issues Audry's work was shifted to completely focus on implementing bootstrap for the web page.

Ellie: 

 * Clean up testing and code for edge cases and error handling of meeting creation

Tuoheng: 

 * Finalize tests

Audry: 

 * Starting on bootstrap addition

Michael:

 * Continue work for administrator features

Moriz: 

 * Test API keys on the deployed page (waiting for pull requests to go through)

 * Work on filtering for the different access permissions (guardians, nurses, students complete)

 * Student transfer feature


 # 2021-12-10 Teleconference using Teams
## Attended by Audry (had to leave early), Ellie, Michael, Moriz, Tuoheng

We had a quick check-up on progress. Nothing really discussed

Ellie: 

 * Clean up testing and code for edge cases and error handling of meeting creation

Tuoheng: 

 * Finalize tests

Audry: 

 * Starting on bootstrap addition

Michael:

 * Continue work for administrator features

Moriz: 

 * Test API keys on the deployed page (waiting for pull requests to go through)

 * Work on filtering for the different access permissions (guardians, nurses, students complete)

 * Student transfer feature

 # 2021-12-10 Teleconference using Teams (Second Meeting)
## Attended by Audry (had to leave early), Ellie, Michael, Moriz, Tuoheng

Because not all work had been submitted yet we decided to delay the Group Eval discussion until Saturday.
We decided on our strategy for the next two days. Moriz and Michael would work together to test the emailing system for release. Everybody else would try to complete their section so that we could do all our merges.
Scheduled another on Saturday at 2pm

Ellie: 

 * Clean up testing and code for edge cases and error handling of meeting creation

Tuoheng: 

 * Finalize tests

Audry: 

 * Starting on bootstrap addition

Michael:

 * Continue work for administrator features

Moriz: 

 * Test API keys on the deployed page (waiting for pull requests to go through)

 * Work on filtering for the different access permissions (guardians, nurses, students complete)

 * Student transfer feature
