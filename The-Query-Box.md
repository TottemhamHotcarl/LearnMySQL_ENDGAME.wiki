The Query box interface (TheQueryBox.java) is composed of a the query box text area , output text area and two buttons i.e. execute and save. The user enters their query in the text area. To run the query on their SQL database, they click on the execute button which results on the following sequence of events:
 
1.The query is sent their SQL database and executed.
2. The result of the query is stored in a result set.
3.The query is then displayed on the output text area that has edit set to edit off.

If a user would like to save the query then they click on the save button which brings up the savequery_UI. To save the query:

1. The user must enter a query_name and click save.
2. Clicking save sends the query to our SQL database where the query is stored on the HISTORY table.


   
