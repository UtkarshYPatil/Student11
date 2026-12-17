# Student 11 - FSD-II Practical Exam

## Program 1 (E06): Servlet Login with Predefined User Credentials

Folder: `Student11_P1`

Create a login form and a LoginServlet that validates three predefined users: admin/admin123, student/student123 and faculty/faculty123. For valid credentials, display a personalised welcome message; for invalid credentials, display a clear error and provide a link to try again. Do not display the password in the response. Keep the validation logic separate so it can later be replaced with database authentication.

Web app: open the folder in IntelliJ as a Maven project and deploy it to Tomcat 10/11 (e.g. SmartTomcat).

## Program 2 (H08): Role-Based Student and Faculty Portal Using HttpSession

Folder: `Student11_P2`

Develop a role-based portal using JSP and Servlets with predefined accounts: admin/admin123, student/student123 and faculty/faculty123. Authenticate users in LoginServlet and store username and role in HttpSession. Route users to role-specific dashboards: Admin—manage students, manage faculty and view reports; Student—view profile, marks and attendance; Faculty—view students, enter marks and view timetable. Protect each dashboard against unauthorised role access, display the logged-in user's details and implement logout using session invalidation.

Web app: open the folder in IntelliJ as a Maven project and deploy it to Tomcat 10/11 (e.g. SmartTomcat).
