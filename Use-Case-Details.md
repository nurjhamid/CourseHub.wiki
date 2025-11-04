# Use Case Details

## **Title: Register Account**

**Actor:** Student (New User)  
**Scenario:**

1. User selects “Register Account.”  
2. System displays registration form.  
3. User enters personal information and submits.  
4. System validates and saves new account.  
5. User receives verification notification (if required).  

**Exception:**

* Email/username already registered.  
* Invalid/missing required fields.  
* Weak password rejected.  
* Database/system failure.  

**Preconditions:**

* User not logged in.  
* Database and email/notification services available.  
* System supports new registrations.  
* User has unique valid communication details (email/phone).  

**Postconditions:**

* New user account created in system database.  
* Account status may be “Unverified” until confirmed.  
* Activity logged in the system audit trail.  
* User may proceed to login page.  

---

## **Title: Login**

**Actor:** Student, Administration  
**Scenario:**

1. User opens login page.  
2. Enters credentials.  
3. System validates through Authenticate User use case.  
4. On success → redirect to dashboard based on role.  

**Exception:**

* Wrong credentials.  
* Account suspended, banned, or unverified.  
* System unavailable.  

**Preconditions:**

* Valid account exists in system.  
* Network & authentication module running.  
* User not already logged in.  

**Postconditions:**

* Successful authentication session started.  
* Dashboard access granted with proper role permissions.  
* Login activity stored in system logs.  

---

## **Title: Authenticate User**

**Actor:** System  
**Scenario:**

1. System checks submitted credentials.  
2. Verifies password hashing and account state.  
3. Returns authorization result to Login use case.  

**Exception:**

* Invalid credentials.  
* Account disabled.  
* Authentication server failure.  

**Preconditions:**

* Authentication database accessible.  
* Credentials submitted from login action.  

**Postconditions:**

* If valid → access token/session generated.  
* If invalid → authentication attempt logged for security.  
* Role-based access permissions identified.  

---

## **Title: Student Dashboard**

**Actor:** Student  
**Scenario:**

1. Student logs in → dashboard loads.  
2. System shows enrolled courses, announcements, and grade alerts.  
3. Student may navigate to grades, enrollment, or course details.  

**Exception:**

* Data fetch errors → partial dashboard shown.  

**Preconditions:**

* Student authenticated and authorized.  
* Student account is active.  

**Postconditions:**

* Student has access to learning-related features.  
* Student navigation is tracked for usability analytics.  

---

## **Title: Administration Dashboard**

**Actor:** Administration  
**Scenario:**

1. Admin logs in → dashboard loads.  
2. System displays course management and grading options.  
3. Admin selects required operation.  

**Exception:**

* Data/server error → dashboard partially available.  

**Preconditions:**

* Admin authenticated with higher privileges.  
* Admin account active.  

**Postconditions:**

* Admin can perform academic control operations.  
* Changes/errors logged for auditing.  

---

## **Title: Enroll in Courses**

**Actor:** Student  
**Scenario:**

1. Student chooses course to enroll in.  
2. System checks eligibility, capacity, enrollment period.  
3. Enrollment confirmed.  

**Exception:**

* Course full / prerequisites missing.  
* Enrollment period closed.  
* Database save error.  

**Preconditions:**

* Student authenticated and not already enrolled in that course.  
* Course available and open for enrollment.  

**Postconditions:**

* Enrollment record added.  
* Updated student and course enrollment count.  
* Notification may be sent to relevant parties.  

---

## **Title: View Enrolled Student**

**Actor:** Administration  
**Scenario:**

1. Admin selects course → “View Enrolled Students.”  
2. System listed with student details.  

**Exception:**

* No enrolled students.  
* Unauthorized course access.  

**Preconditions:**

* Admin logged in with permission to view student data.  
* Course exists with enrollment records.  

**Postconditions:**

* Admin can manage enrollment or grades.  
* System logs admin viewing access for security.  

---

## **Title: View Grades**

**Actor:** Student  
**Scenario:**

1. Student selects “View Grades.”  
2. System retrieves and displays published grades.  

**Exception:**

* Grades not released yet.  
* Database error.  

**Preconditions:**

* Student logged in.  
* Student must be enrolled in at least one course.  

**Postconditions:**

* Updated grade status visible to student.  
* View event stored for academic logs.  

---

## **Title: View Course Details**

**Actor:** Student / Administration  
**Scenario:**

1. User selects any course.  
2. System shows details: title, instructor, description, schedule.  

**Exception:**

* Course restricted or archived.  
* Data load failure.  

**Preconditions:**

* Course exists in catalog.  
* User authenticated (if required for restricted info).  

**Postconditions:**

* User informed about course offering.  
* Further actions possible (enroll / edit / manage).  

---

## **Title: Add Course**

**Actor:** Administration  
**Scenario:**

1. Admin selects “Add Course.”  
2. Inputs course data and saves.  
3. System validates and adds to catalog.  

**Exception:**

* Duplicate course code.  
* Missing required data.  
* Write failure to DB.  

**Preconditions:**

* Admin authorized to create courses.  
* Valid course data submitted.  

**Postconditions:**

* New course listed in system.  
* Audit entry recorded.  

---

## Title: **Edit Course**

**Actor:** Administration  
**Scenario:**

1. Admin selects existing course → edits data.  
2. System validates changes and updates.  

**Exception:**

* Invalid updates (credits, code conflicts).  
* Editing blocked if course active with students (policy-based).  

**Preconditions:**

* Course exists.  
* Admin has edit permission.  

**Postconditions:**

* Updated course info stored.  
* System keeps modification audit history.  

---

## **Title: Delete Course**

**Actor:** Administration  
**Scenario:**

1. Admin selects course → delete option.  
2. System confirms removal.  
3. Course archived/deleted based on policy.  

**Exception:**

* Students currently enrolled → deletion blocked or extra approval needed.  
* Database failure.  

**Preconditions:**

* Admin authorized for deletion.  
* Course exists and safe to remove per policy.  

**Postconditions:**

* Course removed from catalog.  
* Course state changed to “Archived/Deleted.”  
* System logs deletion.  

---

## **Title: Assign Grades**

**Actor:** Administration  
**Scenario:**

1. Admin opens enrolled student list.  
2. Selects student → enters grade.  
3. System validates and saves.  

**Exception:**

* Invalid grading format.  
* Grade period closed/locked.  

**Preconditions:**

* Admin instructor assigned to that course.  
* Student enrolled in that course.  

**Postconditions:**

* Grade stored in student’s records.  
* Notification sent to student (optional).  
* Action logged.  

---

## **Title: Update Grades**

**Actor:** Administration  
**Scenario:**

1. Admin selects existing grade.  
2. Makes changes and confirms update.  
3. System validates and saves new grade.  

**Exception:**

* Grade update period expired.  
* Not enough permission.  

**Preconditions:**

* Grade previously assigned.  
* Admin authenticated with grade modification rights.  

**Postconditions:**

* Updated grade overwritten with new record.  
* Old grade stored in audit history.  

---

## **Title: Manage Course**

**Actor:** Administration  
**Scenario:**

1. Admin selects “Manage Course.”  
2. System provides options: Add, Edit, Delete Course.  
3. Admin performs desired action.  

**Exception:**

* Unauthorized action attempted.  
* Data load failure.  

**Preconditions:**

* Admin authenticated with course management rights.  
* Courses exist in catalog.  

**Postconditions:**

* Courses modified based on chosen operation.  
* Full update logged for system integrity.  

 
