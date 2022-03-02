**1. Introduction:**

**Purpose**

The purpose of this document is to build an online system to manage students, teachers and
administrative staff to ease the educational institution management.
Intended Audience
Project developers, software quality assurance team, administrative staff and institution IT head.

**Intended Use**

This project is useful to students, teachers and other administrative staff. It also includes the
developers, software and IT team members of the institutions.
Product Scope
The software will allow schools and colleges to efficiently manage the students, teachers and
staff. The software will allow students to update their profile, manage their classes, and keep
track of their grades. The faculties can choose their desired courses for a particular tenure, check
the student list, change status to active/inactive, assign grades to students.
Administrative/responsible staff can have a control on the overall directory with responsibilities
including registering students, faculties, introducing classes and other maintenance.

**Benefits -**

Faster and reliable.

Easy management.

Time saving.

Paperless work.

Requires less man-power and human working hours.

Platform independent.

Interactive GUI.

**Objectives and Goals -**

The objective of this project is to ease the management of educational institutions. It is aimed to
mitigate complications that arise during online classes. The software can handle the important
management issues interactively and real time intended by its users. Therefore, the goal is to
provide an all under one roof solution to educational institutions management which will be time
and energy efficient, user friendly and multi-purpose.

**Risk Definitions**

Our software database is not uploaded or hosted in any sort of 3rd party cloud platform which
makes it server side machine dependent. Thus, any accident or failure to the server side will lead
to loss of data of the existing institutions.

**2. Overall Description:**

This project is a management system for educational institutions where the administration has
control over the directories, such as adding and removing students, teachers, and new courses in
the system, the students can view their courses and grades, add or remove courses for a particular
semester, and the teachers can view their students, add or remove courses and assign grades to
students.

**User Classes and Characteristics**

The primary user class in this system are the administration and the administrative staff as they
have full control over the directories of the system. The secondary users are the teachers and
students. The primary users, the admin panel, will have access to the system by logging in first,
and then they can perform their tasks. The secondary users, teachers and students, will need to
access this online platform by first registering and then logging in to view pages and perform the
permitted actions.

**User Needs**

An educational institution needs to keep track of the status of the staff, teachers and students and
all necessary information pertaining to them, make certain information accessible to specific
people, and allow them to take actions and process those actions. This online management
system takes care of all these needs, and is aimed for educational institutions to ease the process
of interaction of admin, students and teachers and keep information well organized and easily
accessible.

**Operating Environment**

The front end of the project will be developed by using HTML and CSS, the back end will be
developed by using ejs and Node.js framework, and the database used will be Mongo DB. These
will be used to make the system interactive and responsive.

**Constraints**

The website view is not compatible with mobile screens and there are no mobile apps for android
and iOS. Users need to use the web app to view the pages.

**Assumptions**

The intended users will have knowledge on how to operate and navigate through the system, and
the system will be robust and responsive.

**3. Requirements:**

**Functional Requirements:**

**1) Register students and faculties**

User Story: As a new user, I want to register an account using my ID and password so that others
cannot access it.

Confirmation:
Success- valid account created and registered to database after getting ID and password.
Failure- display message:
a) incorrect ID, please try again (ID must be 10 digits)
b) passwords did not match, please try again

**2) Log in**

User Story: As a registered user, I want to log in with my ID and password so that no one else
can access my account.

Confirmation:
Success- valid user logged in and referred to dashboard.
Failure- display message:
a) incorrect password, please try again.
b) incorrect ID, please try again.

**3) View grades and courses**

User Story: As a student, I want to easily see my grades and courses for all semesters.

Confirmation:
Verify that users can view their grades and courses for any semester
Verify that grades and courses are easily accessible from the student dashboard.

**4) Update personal information for students**

User Story: As a student, I want to quickly update my personal information from the system.

Confirmation:
Verify that students can easily update their personal information such as phone number, home
address and email address.
Verify that the information is updated instantly.

**5) Add courses by faculties and students**

User Story: As a student or faculty, I want to select my own courses at my convenient timings.

Confirmation:
Verify that students and faculties can select courses from a list.
Verify that students and faculties are assigned to the course after selection.

**6) Drop courses by students**

User Story: As a student, I want to drop courses

Confirmation:
Verify that students can drop their courses from their dashboard
Verify that students are removed from the course after drop.

**7) Assigning grades by faculties**

User Story: As a faculty, I want to assign grades for the course through the system.

Confirmation:
Verify that faculties can assign grades to individual students in the course.
Verify that grades are correctly assigned to students.

**8) Add students and faculties by admin**

User Story: As an admin, I want to add students and faculties to the system so that they can
register their own accounts.

Confirmation:
Verify admins can add students and faculties to the system.
Verify that added students and faculties can register and create their accounts.

**9) Assign courses by admin**

User Story: As an admin, I want to assign courses to the system so that students and faculties can
select them.

Confirmation:
Verify admins can add courses to the system.
Verify that students and faculties can select assigned courses from a list.

**Nonfunctional Requirements**

**1) Security:**

There should be proper security so that unauthorized users cannot access data of other users. In
this project, privacy of data of students and faculties is very important so security will be
provided by login authentication. No one can change the password without logging into the
account.

**2) Performance:**

The system database must be updated in real time. It should be always available and can give
access to many users at the same time.

**3) Usability:**

The system should be easy to use and accessible for both students and faculties. The dashboard
should be clear and precise so that users can easily find the features they are looking for.

**4) Quality:**

The system should be able to give fast and efficient service to all its users. Reliability, flexibility
and availability will be the key focus
