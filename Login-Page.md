Login System:

The login screen in (MyUI.java) is has two textfield for username and password. The users enter there wits username and password and then we check against wits Ldap server to see if there are a wits students, if so we get there name, email, student number and it stored in class called Person, we also store it in a static class called User where the person is stored. If there are not student then we say wrong password or username.


We then check if it they first time logging in:
 * If it they first time:
1. We create a database for them called d<student_no>.

2. We create a user called d<student_no> in mysql with only access to there database.

3. We send them to the WelcomeUI page.


*If not first time we send them to WelcomeUI


