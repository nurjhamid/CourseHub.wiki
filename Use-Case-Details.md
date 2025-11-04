# Use Case Details

## Title: Register Account
**Actor:** Student (New User)  
**Scenario:**

1. User selects “Register Account.”  
2. System displays registration form.  
3. User fills required information and submits.  
4. System validates and creates the user account.  
5. Verification email/SMS may be sent, based on policy.  

**Exception:**

1. Duplicate email/username → error message.  
2. Weak password → prompt for stronger password.  
3. Required fields missing → show validation errors.  
4. System/database error → registration fails.  

**Precondition:**

1. User is not logged in.  

**Postcondition:**

1. A new user account is created (pending verification if required).  

---

## Title: Login
**Actor:** Student, Administration  
**Scenario:**

1. User navigates to Login page.  
2. Inputs username/email and password.  
3. System forwards credentials to Authenticate User.  
4. On success → redirect based on role (student/admin dashboard).  

**Exception:**

1. Invalid credentials → show error message.  
2. Account locked/suspended/not verified → block and notify.  

**Precondition:**

1. User has a registered account.  

**Postcondition:**

1. User session is established.  

---

## Title: Authenticate User
**Actor:** System  
**Scenario:**

1. System validates login credentials.  
2. Confirms role, status, and permissions.  
3. Returns authentication success/failure to Login use case.  

**Exception:**

1. Invalid credentials.  
2. Authentication service down.  
3. Account access restricted.  

**Precondition:**

1. Login attempt provided credentials.  

**Postcondition:**

1. Authentication result returned (session start if success).  

---

## Title: Student Dashboard
**Actor:** Student  
**Scenario:**

1. After authentication, student is redirected to Dashboard.  
2. System displays overview: enrolled courses, grades status, etc.  
3. Student may access View Grades, Enroll, View Course Details etc.  

**Exception:**

1. Data retrieval failure → partial dashboard.  

**Precondition:**

1. Student authenticated.  

**Postcondition:**

1. Student can navigate to student functions.  

---

## Title: Administration Dashboard
**Actor:** Administration  
**Scenario:**

1. Admin login success → Dashboard loads.  
2. System shows options: Manage Course, View Enrolled Students, Grade Management.  
3. Admin selects desired action.  

**Exception:**

1. Authorization failure → deny access.  
2. System data load error → dashboard partially loaded.  

**Precondition:**

1. Admin authenticated.  

**Postcondition:**

1. Admin can perform operations based on privileges.  

---

## Title: Enroll in Courses
**Actor:** Student  
**Scenario:**

1. Student selects a desired course.  
2. System checks prerequisites, availability, enrollment period.  
3. If eligible → enroll and confirm.  

**Exception:**

1. Course full / not eligible → show reason.  
2. Enrollment period closed → enrollment denied.  
3. DB error.  

**Precondition:**

1. Student authenticated and eligible.  

**Postcondition:**

1. Student is enrolled (or waitlisted).  

---

## Title: View Enrolled Student
**Actor:** Administration  
**Scenario:**

1. Admin opens a course management section.  
2. System displays student list with enrollment status.  
3. Admin may select actions like assigning/updating grades.  

**Exception:**

1. No enrollment found → show message.  
2. DB retrieval error.  

**Precondition:**

1. Admin authenticated and authorized.  

**Postcondition:**

1. Admin sees enrolled students for selected course.  

---

## Title: View Grades
**Actor:** Student  
**Scenario:**

1. Student selects “View Grades.”  
2. System retrieves and displays published grades.  

**Exception:**

1. Grades not yet released → show “Pending.”  
2. Unauthorized request → deny access.  

**Precondition:**

1. Student authenticated and enrolled in courses.  

**Postcondition:**

1. Grade information shown to student.  

---

## Title: View Course Details
**Actor:** Student, Administration  
**Scenario:**

1. User selects a course.  
2. System displays course information and actions (Enroll/Edit/Manage).  

**Exception:**

1. Course archived or restricted → permission denied.  
2. Data missing → incomplete view.  

**Precondition:**

1. Course exists in catalog.  

**Postcondition:**

1. User can explore course or perform eligible operations.  

---

## Title: Add Course
**Actor:** Administration  
**Scenario:**

1. Admin selects “Add Course.”  
2. Inputs course info.  
3. System validates and saves course.  

**Exception:**

1. Duplicate course code.  
2. Missing data.  
3. System write failure.  

**Precondition:**

1. Admin authenticated with create rights.  

**Postcondition:**

1. New course available in catalog.  

---

## Title: Edit Course
**Actor:** Administration  
**Scenario:**

1. Admin selects an existing course → Edit option.  
2. System shows editable fields.  
3. Admin modifies and saves → update stored.  

**Exception:**

1. Validation errors.  
2. Conflicting updates by other admins.  

**Precondition:**

1. Admin authenticated and authorized.  

**Postcondition:**

1. Course details updated.  

---

## Title: Delete Course
**Actor:** Administration  
**Scenario:**

1. Admin selects “Delete Course.”  
2. System checks enrollment status → ask confirmation.  
3. Course removed or archived.  

**Exception:**

1. Students currently enrolled → block or require override.  
2. Database error → deletion fails.  

**Precondition:**

1. Admin authorized.  
2. Course must exist.  

**Postcondition:**

1. Course deleted/archived or unchanged if failed.  

---

## Title: Assign Grades
**Actor:** Administration  
**Scenario:**

1. Admin opens enrolled student list.  
2. Inputs grade for selected student(s).  
3. System validates and saves grade.  

**Exception:**

1. Invalid grading scale.  
2. Locked grade period → denied.  

**Precondition:**

1. Students enrolled.  
2. Admin authorized for grading.  

**Postcondition:**

1. Grades stored into grade records.  

---

## Title: Update Grades
**Actor:** Administration  
**Scenario:**

1. Admin selects previously assigned grade.  
2. Modifies and submits updated grade.  
3. System saves changes with audit tracking.  

**Exception:**

1. Grade locked after publishing deadline.  
2. Unauthorized access.  

**Precondition:**

1. Grades already assigned.  
2. Admin authenticated.  

**Postcondition:**

1. Updated grade recorded with history.  

---

## Title: Manage Course
**Actor:** Administration  
**Scenario:**

1. Admin selects “Manage Course.”  
2. System displays list of courses with actions:  
   * Add Course (include)  
   * Edit Course (extend)  
   * Delete Course (extend)  
3. Admin selects and performs action.  

**Exception:**

1. No permission for desired action.  
2. Course data fails to load.  

**Precondition:**

1. Admin authenticated.  

**Postcondition:**

1. Course list updated based on the selected operation.  
