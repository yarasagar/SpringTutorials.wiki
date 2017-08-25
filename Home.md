Before moving into Spring project.
Done:
Created JdbcStatement java class to access the database and executed all the queries except select.
Next newly added 4 files(HelloWorld,first.jsp,jdbc,web.xml) are used to get the select query output on the browser.

Under Process:
Below queries are going to use to display all tables information:

SELECT * FROM INFORMATION_SCHEMA.SCHEMATA

SELECT * FROM INFORMATION_SCHEMA.TABLES WHERE table_schema = 'information_schema'
Standards like systables,sysviews,basetables and base views

SELECT * FROM INFORMATION_SCHEMA.TABLES WHERE table_schema = 'test' and table_type='base table'	(according to standards)
SELECT * FROM INFORMATION_SCHEMA.TABLES WHERE table_schema = 'test' and table_type='base table'	(according to standards)

SELECT *  FROM INFORMATION_SCHEMA.COLUMNS  WHERE table_name = 'dummy'

TO Do:
Need to learn how to create Hierarchy tree in java script.