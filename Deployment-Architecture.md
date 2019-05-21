Server database
It is data storage that stores data about the user and their history. Vaadin runs the server and it uses JDBC to send a request to the server database. The response is sent using JDBC too.

User Database
It is a data storage that stores a user's tables.

![Deployment](https://user-images.githubusercontent.com/47745894/55438095-f8465d00-55a0-11e9-8ae6-92a8abdb69ba.png)

Our deployment diagram has three components which include: LDAP,User, and Server.

The user gets to connect to the website, on the website the user enters their username and their password. If it is their first-time login then we create the User's database called d"student_no" in the lamp server and add them to the server database student table. The LDAP provide us with students information.