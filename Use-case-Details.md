**Title**: Update Information 

**Actor:** Admin, Faculty, Student 

**Scenario**: 

* Admin can update the information of faculties, students and courses. 
* Faculties can update the information of their own profile, courses and assigned grades. 
* Students can update the information of their own profile. 

**Exception**:
* Handling frequent data requests can slow down the server. 
* User Input error. 

**Precondition**: 
* Users have devices that support internet service. 
* Users have internet connection. 
* Users are familiar with web browsing and can interact with website. 
* Users have to register on the system. 
* Users have to be logged into the system. 
* Users must have access and permission to change the information. 

**Post condition:** 
* Successful: Information is updated. 
* Unsuccessful: Information is not updated. Show an error message and ask to try again. 
* Exception: Stay on the same page if possible. 
 

**Title**: View Grades 

**Actor**: Admin, Faculty, Student 
 
**Scenario**:
 
* Admin can view all the grades of all students from all courses. 
* Faculties can view all the grades of all students in the courses they are assigned in. 
* Students can view only their own grades of the courses they are assigned in.

**Exception**: 
* Handling frequent data requests can slow down the server. 

**Precondition**: 
* Users have devices that support internet service. 
* Users have internet connection. 
* Users are familiar with web browsing and can interact with website. 
* User has to register on the system. 
* Users have to be logged into the system. 
 
**Post condition**: 
* Successful: Grade is shown. 
* Unsuccessful: Grade is not shown possibly due to network error or heavy traffic. Users can get an error message asking to try again in some time. 
* Exception: Stay on the same page if possible. 
 
**Title**: View Courses 

**Actor**: Admin, Faculty, Student 

**Scenario**: 

* Admin can view all the courses available. 
* Faculties can view all the courses available. 
* Students can view all the courses available. 

**Exception**: 

* Handling frequent data requests can slow down the server. 
* The course being requested to view does not exist. 

**Precondition**: 

* Users have devices that support internet service. 
* Users have internet connection. 
* Users are familiar with web browsing and can interact with website. 
* User has to register on the system. 
* Users have to be logged into the system. 
* Course must already be created and added by the admin. 

**Post condition**: 

* Successful: Course is shown. 
* Unsuccessful: Course is not shown. Users can get an error message asking to try again in some time or check if they entered the course name properly. 
* Exception: Stay on the same page if possible. 
 
**Title**: Add Courses
 
**Actor**: Admin, Faculty, Student 

**Scenario**: 

* Admin can add a course so that faculties and students can view and add it. 
* Faculties can add a course they wish to be assigned to. 
* Students can add a course they wish to enroll in. 

**Exception**: 

* Handling frequent data requests can slow down the server. 

**Precondition:**

* Users have devices that support internet service. 
* Users have internet connection. 
* Users are familiar with web browsing and can interact with website. 
* User has to register on the system. 
* Users have to be logged into the system. 
* The course must not already be full if a student wants to add it. 
* Course must not already have a faculty if a faculty wants to add it. 

**Post condition**: 

* Successful: Course is added. 
* Unsuccessful: Course is not added. Students/Faculty gets an error message saying the course capacity is already full and ask to try adding another course. 
* Exception: Stay on the same page if possible. 
 
**Title**: Assign Grades 

**Actor**: Faculty 

**Scenario**: 

* Faculty can assign grades to students in a course they are teaching. 
* The faculty has to choose a student from the course and enter their marks and grades. 
* The grade will then be assigned to the student. 

**Exception:** 

* Handling frequent data requests can slow down the server. 
* User input error 

**Precondition:**

* Users have devices that support internet service. 
* Users have internet connection. 
* Users are familiar with web browsing and can interact with website. 
* User has to register on the system. 
* Users have to be logged into the system. 
* The student must still be in the course and not have dropped it to be assigned a grade. 

**Post condition** :
* Successful: Grade is assigned to the student. 
* Unsuccessful: Grade is not assigned. Faculty can get an error message asking to try again in some time or check if they entered a valid grade. 
* Exception: Stay on the same page if possible. 
 
 
**Title**: Drop Courses 

**Actor**: Student 

**Scenario**: 
* Students can drop a course they are enrolled in. 
* Students have to select the course from their list of courses. 
* Students have to provide confirmation to the system before their course can be dropped. 

**Exception**: 
* Handling frequent data requests can slow down the server. 
* User confirmation failed. 

**Precondition**: 
* Users have devices that support internet service. 
* Users have internet connection. 
* Users are familiar with web browsing and can interact with website. 
* User has to register on the system. 
* Users have to be logged into the system. 
* The student must still be in the course. 
* Students can only drop the course within the time period course dropping is allowed. 

**Post condition**: 
* Successful: Course has been dropped by the student. 
* Unsuccessful: Course has not been dropped. User can get an error message asking to try again in some time or the user confirmation failed. 
* Exception: Stay on the same page if possible. 




