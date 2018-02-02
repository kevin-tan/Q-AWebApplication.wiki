## Configuring MySQL Workbench
1. First download and install [MySQL workbench](https://dev.mysql.com/downloads/installer/) through the MySQL installer.
2. After installing, on the MySQL workbench, click on add a connection <br/>
![](https://cdn.discordapp.com/attachments/402645062674022411/409121380714676225/unknown.png)
3. Give the connection a name, with the host name as `den1.mysql6.gear.host`, username as `qawebapplicaton`, press `Test Connection`and enter the password provided in the `application.properties` file. Make sure to `Store in Vault` so you don't have to re-input the password every time you want to reconnect to the database server.
4. Once connected you will be able to see the database under `SCHEMAS`, expand the `qawebapplicaton` and expand the `Tables`. You will then be able to see all the different tables available storing our data.
5. To open one table, hover over the table name, and click on the grid icon on the far right, <br/>
![](https://cdn.discordapp.com/attachments/402645062674022411/409122795268866050/unknown.png)
6. You will be able to see the table with all the data stored into it. Whenever there is an update in the database it is important to refresh the tables and re-sync all the data. This can be done by right clicking the database and hit `Refresh all`, and re-open the tables.
## Testing backend with Postman
1. First download and install [Postman](https://www.getpostman.com/).
2. Open Postman and skip sign-up (or you can sign-up if you want), and start writing requests.
3. All request begin with `http://localhost:8080/` , followed by the REST endpoints provided on the wiki page [REST API](https://github.com/kevin-tan/Q-AWebApplication/wiki/REST-API-(updated-frequently))
- If you're doing a PUT/POST request you must also include a body of the json including the properties of the object you want to send. You must also chose the `JSON (application/json) type` . <br/>
![](https://cdn.discordapp.com/attachments/346330895113781250/409125667339239425/unknown.png)
- An example below is a typical POST of a question/response,
```
{
  "message":"..."
}
```
**NOTE:** Changes can be made to the object properties so the json content will change.
## Clearing the database
- Using this line `SET FOREIGN_KEY_CHECKS=0; DROP TABLE table_name; SET FOREIGN_KEY_CHECKS=1;` , we it will drop the table named `table_name` . 
- Be sure the database is selected under the `SCHEMA`, to execute press on the lightning icon at the top of the application in mySQL workbench.
- To drop multiple tables in one script write the following, <br/>
```
SET FOREIGN_KEY_CHECKS=0; DROP TABLE table_name_1; DROP TABLE table_name_2; DROP TABLE table_name_3; SET FOREIGN_KEY_CHECKS=1;
```