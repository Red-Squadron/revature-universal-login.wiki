Requirements
-------------
- Eclipse IDE (Java EE)
- Web Logic server
- Oracle SQL Developer

Eclipse Setup
-------------
- Open Eclipse
- File -> Import -> Maven -> Existing Maven Projects (Select project folder)
- Make sure the "/pom.xml" checkbox is select -> Then click finish
- Start the WebLogic server
- Open the index.html located in "src/main/webapp/index.html"
- Right click on index.html and then "Run As" -> "Run on Server"
- Select WebLogic server and click finish

Database Setup
--------------

Option 1 - Local
To create a database locally to use this application, perform the following steps:
- Open Oracle SQL Developer
- Open a connection (click on green plus sign)
- Connection Name -> RUL-Login
- Username -> RULUser
- Password -> (some password)
- Hostname -> localhost
- Port -> 1521
- SID -> ex
- Navigate to UserDAO.java (src->main->java->dao->UserDao.java)
- Set the username and password on lines 33 and 34 to RULUser and your password
- Set the url at line 32 to jdbc:oracle:thin:@localhost:1521:xe
- Click test, it should say success, then click connect
- Run the files from SingleLoginSQL in the following order: KillTables.sql, SalesForceMock.sql, UserRegistrationMock.sql, Procedures.sql, SFMockProcedure.sql

Option 2 - RDS
In order to connect to the RDS currently established for this project, perform the following steps:
- Open Oracle SQL Developer
- Open a connection (click on green plus sign)
- Connection Name -> RUL-Login
- Navigate to UserDAO.java (src->main->java->dao->UserDao.java)
- The UserDao.java contains the credentials for rest of the fields for the database connection
- Username -> It is in line 33 (UserDao.java)
- Password -> It is in line 34 (UserDao.java)
- Hostname -> ruldb.chueiwozbnfz.us-east-1.rds.amazonaws.com
- Port -> 1521
- SID -> RULORCL
- Click test, it should say success, then click connect
- Run the files from SingleLoginSQL in the following order: KillTables.sql, SalesForceMock.sql, UserRegistrationMock.sql, Procedures.sql, SFMockProcedure.sql


