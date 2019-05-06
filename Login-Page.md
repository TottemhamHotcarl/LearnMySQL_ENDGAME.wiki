Login System:

The login screen in (MyUI.java) has two textfield for username and password. The users enter there wits username and password and then we check against the wits LDAP server to see if there are wits students if so we get their name, email, student number and are stored in a class called Person, we also store it in a static class called User where the person is stored. If there are not student then we say wrong password or username.


We then check if is their first time logging in:
 * If it is their first time:
1. We create a database for them called d<student_no>.

2. We create a user called d<student_no> in MySQL with only access to there database.

3. We send them to the WelcomeUI page.

![firstTimeLogin](https://user-images.githubusercontent.com/47745894/57238411-9f4b6800-7029-11e9-8b39-74a7278f2998.jpg)
*If not first time we send them to WelcomeUI

