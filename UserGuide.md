There are 4 different types of accounts to work with, each of type has their own actions they can take and information they can view. 

App url: https://nrsmedtracker.herokuapp.com/

Note some JavaScript functions do not work on https so please use http://nrsmedtracker.herokuapp.com/ instead for those pages (this is just to show functionality and could be fixed for a real production system).

Nurse Login (email = "atro@phy.com", password = "12345")

Administrator Login (email = "hell@bear.com", password = "12345")

Student Login (email = "david@wang.com", password = "12345")

Guardian Login (email = "steven@steel.com", password = "12345")

## Student 

One of the students that the system is loaded with can be logged into using the email “david@wang.com” and the password “12345”.  

When a student logs in they get sent to their own show page where they can see information relevant to them. Among that information is the contact information of their registered guardians and their upcoming meetings. Students also have a navigation bar which leads them to their medication assignments and back to their home page. The medication assignment pages simply provide information about which medications they currently have to take or used to take in the past. 


## Guardian 

Guardians are similar to students. One of the accounts loaded in is “putin@vlad.com”, also with the password “12345”. 

Similar to students, when a guardian logs in they get sent to their own show page where they can see information relevant to them. This home page also allows them to navigate to the pages of their related students and contains a list of all upcoming meetings of their students. The navigation bar for guardians simply allows them to return to their main page.  

Guardians have access to all the information that their students have access to. 


## Administrator 

The system is seeded with an administrator user with email hell@bear.com and password 12345.  

The main role of an administrator is to manage the medication tracker system for their school district and to be able to take certain actions that would have otherwise had to be done by the developers. When an administrator logs in, they will have four main pages they can access through the navigation bar. 

The default page is a stats page which currently shows the number of meetings nurses have across all schools in their school district per each day. The main purpose of this page is to bring a new capability for school district administrators to monitor what is happening with nurses across all schools and assess efficiency of medication distribution. This page would likely be adjusted in advanced for a particular customer based on their needs to show relevant metrics. (_Note: You need to open the application with http:// instead of https:// for the JavaScript to function properly_)  

The next page is for managing nurses. By default, an administrator would see the list of all nurses in their school district with their login email and school. From this page, the administrator can edit info or add a new school nurse. When adding a new nurse for a school, the nurse is automatically emailed their login information and will be able to access the application and assign medications and meetings for the students at their school.  

The schools page allows a school district administrator to add schools to the system as well as manage any changes that may occur. By default, the administrator sees a list of all the schools in their system. From this page they are able to either add a new school. They can also edit or delete a school which will be useful for an administrator if a school gets renamed or removed. However, they will be unable to remove schools which still have students and nurses.  

The final page is for managing medications. Here an administrator can add medications which can be used by a nurse to assign to students who need a prescription. The system only allows the administrator to add medications since it is their role to determine what medications the school is allowed to give out and what they carry in inventory. A medication has its name, true name, and dosage. This information can be edited if it is typed incorrectly or removed if there are no longer any medication assignments with that medication. 


## Nurse 

atro@phy.com is one of the seeded nurses and has the password “12345” in order to keep things convenient. 

With this application, a nurse user can add a new schedule with a student, view meeting history, log meetings, manage students, view medications, and assign medications to a student within the same school. 

A nurse user’s default view is where he/she can check schedules. A user can click each meeting’s detail from the list of the schedules. ‘Meeting’s datils’ page will show you date of meeting, information, student's information with medical assignment if there is any. A user can cancel the meeting, log the meeting, or edit the meeting information on the page. (_Note: Realized logging and canceling doesn't work properly after adding bootstrap and deploying at the last minute_)

In 'Add New Schedule’, a nurse must select one student from the list being shown, which is a list of students within the same school as the user to add a meeting with. A nurse only can add a new meeting with an interval of 30 minutes, when there is no conflicting appointment. They can put brief information about the meeting. Also, in ‘View History’ page, a user can check the previous meetings that happened until yesterday. Those meetings could have been checked with logging filters. Logging filter’s value “true” means that the meeting happened(finished) and “false” means the meeting has not happened yet, and “canceled” means that the meeting got canceled for some reason. (_Note: You need to open the application with http:// instead of https:// for the JavaScript to function properly_)

When a nurse is on a meeting page, they can also use various methods to edit the meeting. They can cancel the meeting, edit the information and time and log any notable instances about the meeting like if the wrong medication was given. 

A nurse can also access the student index of their school my using the “Manage Students” button which allows them to see and access any student at their school and even add to the list. Adding a student is simple since it only requires a name, email and birthdate. When a nurse adds a student, they also need to add a guardian for the student which requires their own name and email. The validation then ensures that the emails are following a valid format and are unique. Any issues with the input will be reported in a flash message. 

When a nurse is on the student index page, they can view details about a student and are able to access their medications. Here they can view all of the current medications that the nurse needs to give out to the student, so they are able to schedule meetings for that student. They are also able to assign a new medication for that student. When assigning a medication, the nurse needs to select a medication already in the system which they can also view on the medications index page. They also need to provide a start date, end date, amount, frequency, and additional details so that they know when to schedule meetings and are prepared at those meetings to give out the medication.