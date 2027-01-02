    # Understanding-SQL
  Hi. Before proceeding, ensure that MySQL Server and MySQL Workbench are installed on your computer. The following instructions outline the installation process for Windows and macOS. If both applications are already installed, continue to the next section.
                               
                                           Part 1: Installing MySQL on Windows
                                  
Step 1: Download MySQL Installer
Visit the official MySQL Installer download page.
Select the appropriate installer:
Web Installer: Downloads installation components through an internet connection.
Full Installer: Includes the installation components for offline setup.
Click No thanks, just start my download if prompted.
Open the downloaded installation file.
Select Yes if Windows requests permission to make changes.

Step 2: Accept the License Agreement
Review the license agreement, if presented.
Select I accept the license terms.
Click Next.
Step 3: Select the Installation Type
Locate the Setup Type screen.
Select Full to install the available MySQL components, including MySQL Server and Workbench.
Click Next.
Step 4: Install MySQL
Review the selected components.
Click Execute to begin installation.
Once installation is complete, click Next.
Proceed to Product Configuration.
Part 2: Configuring MySQL Server on Windows
Step 5: Configure the Server
Select Development Computer as the server configuration type.
Keep the default TCP/IP port 3306, unless another application is using it.
Click Next.
Step 6: Configure Authentication
Follow the authentication configuration prompts.
Create a password for the MySQL root account.
Click Next.

Login Credentials

Username: root
Password: The password established during configuration.

Security Note: It's recommended using password as the root password or something else simple to remember for consistency. However, this is insecure. Switch to a strong, unique password after you have set everything up instead.

Step 7: Configure Windows Services
Navigate to the Windows Service configuration screen.
Select Standard System Account.
Retain the remaining default settings unless your environment requires changes.
Click Next.
Step 8: Apply Server Configuration
Review the selected configuration settings.
Click Execute to apply them.
Once configuration is complete, click Finish.
Return to the Product Configuration screen and click Next.
Step 9: Complete Installation
Review the installation summary.
Leave Start MySQL Workbench after Setup selected, if available.
Click Finish.

MySQL Server and MySQL Workbench should now be installed.

Part 3: Connecting MySQL Workbench to MySQL Server
Overview

MySQL Workbench is a graphical application used to interact with MySQL Server.

MySQL Server stores and manages databases, while MySQL Workbench provides an interface for writing queries, viewing records, and administering the server.

A database connection must be established before executing SQL queries.

Step 1: Open MySQL Workbench
Launch MySQL Workbench.
Locate the MySQL Connections section.
Select the existing local connection, if available.

The connection may appear as Local instance MySQL80 or another name, depending on the installed version.

Step 2: Connect to the Server
Select the local MySQL connection.
Enter the root password established during installation.
Click OK.

Once authenticated, MySQL Workbench opens the SQL Editor.

Step 3: Navigate MySQL Workbench
Home Icon: Returns to the MySQL Connections screen.
Connection Tabs: Display active database connections.
SQL Editor: Allows users to write and execute SQL statements.
Schemas Panel: Displays available databases and their objects.

Result: MySQL Workbench is connected to MySQL Server and ready for SQL operations.

                                       Installing MySQL on macOS
Overview

Installing MySQL on macOS generally requires downloading MySQL Community Server and MySQL Workbench separately.

The installation process establishes a local database server and provides the tools needed to manage databases and execute SQL queries.

Step 1: Download MySQL Community Server
Visit the official MySQL website.
Navigate to MySQL Community Downloads.
Select MySQL Community Server.
Choose the appropriate macOS version and processor architecture.
Download the installation package.

Note: Older macOS versions may require a compatible MySQL release from the archives.

Step 2: Install MySQL Server
Open the downloaded installation package.
Click Continue to proceed through the installation screens.
Review and accept the applicable license terms.
Click Install.
Enter your macOS administrator password if prompted.
Step 3: Configure MySQL
Follow the configuration prompts.
Select the appropriate authentication settings.
Create a password for the MySQL root account.
Complete the installation.

Login Credentials

Username: root
Password: Your configured root password.

Use a strong, unique password rather than the generic password suggested.

Step 4: Verify Installation
Open System Settings or System Preferences, depending on your macOS version.
Locate the MySQL configuration panel, if installed.
Verify that MySQL Server is installed and running.
Part 5: Installing MySQL Workbench on macOS
Step 1: Download MySQL Workbench
Visit the official MySQL Workbench download page.
Select the appropriate macOS version.
Download the installation package.
Step 2: Install MySQL Workbench
Open the downloaded file.
Follow the installation instructions.
Move MySQL Workbench into the Applications folder if prompted.
Launch MySQL Workbench.
Step 3: Establish a Database Connection

Open MySQL Workbench.

Select an existing local connection or create a new connection.

Enter the following connection information:

Connection Name: Local MySQL
Hostname: localhost
Port: 3306
Username: root
Password: Your configured root password

Click Test Connection.

If successful, save the connection and open it.

Result: MySQL Workbench is connected to the local MySQL Server and ready for database management.

Summary: MySQL Installation and Configuration
Component	Purpose
MySQL Server	Stores, organizes, and manages relational databases.
MySQL Workbench	Provides a graphical interface for executing SQL queries and managing databases.
Root Account	Administrative account with extensive database privileges.
Port 3306	Default TCP/IP port used for MySQL connections.
Localhost	Refers to the computer hosting the local MySQL Server.
SQL Editor	Interface used to write and execute SQL statements.
Final Outcome

After completing the installation and configuration process, users should be able to:

Access MySQL Server through MySQL Workbench.
Establish and manage database connections.
Create and manage relational databases.
Write and execute SQL queries.
Retrieve, insert, update, and delete database records.
Editorial Improvements

Important: This is a cleaned-up version of download instructions, not an implementation guide for every current MySQL release. The exact screens and installation options may vary by version.

                           Quick Notes and Guide to assist in Learning SQL

A Database Management System (DBMS) is system software for creating and managing databases. The DBMS manages three important things
  1) DATA  2) DATABASE ENGINE 3) DATABASE SCHEMA
     
A Relational Database Management System (RDBMS) is a type of DBMS that stores and manages data in tables consisting of rows and columns, with relationships between tables established through common fields (keys)

RDBMS is the basis for SQL, MS SQL Server, IBM DB2, ORACLE, MYSQL & MICROSOFT ACCESS.

                                      RDBMS TERMINOLOGIES
TABLE: A Table is also considered a convenient representation of relations. A table is the simplest form of data storage. Each table is given a name.

ROW: A single row in the table is called a tuple. 

COLUMN: A Column stores an attribute of the entity.

PRIMARY KEY: A set of columns used to uniquely identify rows of a table. The primary key is unique and not null.

COMPOSITE KEY: is when two or more columns work together to form ONE primary key.

RELATION SCHEMA: is the structure or blueprint of a table in a relational database. It defines:

1) Table Name: The name of the table.
2) Attributes: The columns within the table.
3) Data Types: The type of data each column can store.
4) Constraints: Rules such as PRIMARY KEY, FOREIGN KEY, UNIQUE, and NOT NULL.

STRUCTURED QUERY LANGUAGE (SQL): A domain specific language used in programming and designed for managing data held in an RDBMS. SQL is the set of statements with which all programs and users access data in a database.
SQL enables insertion, updating and deletion of records. The creation of new databases, tables, stored procedures, functions, and views. Setting permissions and controlling access to the databases.

                                      SQL has five sub-languages.
  1) DQL- Data Query Language: Retrieves and displays data from a database without modifying the stored records.
            Primary Command: SELECT
  2) DDL- Data Definition Language: Defines and modifies database structures, including tables, schemas, and other database objects.
            Common Commands: CREATE, ALTER, DROP, TRUNCATE
  3) DML- Data Manipulation Language: Inserts, updates, and deletes data within existing database tables.
            Common Commands: INSERT, UPDATE, DELETE
  4) TCL- Transaction Control Language: Manages database transactions by saving or reversing changes to maintain data consistency.
            Common Commands: COMMIT, ROLLBACK, SAVEPOINT
  5) DCL- Data Control Language: Controls database access and user permissions to protect data from unauthorized operations.
            Common Commands: GRANT, REVOKE

DATA MODELING: The process of discovering, analyzing, representing and communicating data requirements in a precise form called the data model and data models depict and enable an organization to understand its data assets ~ DATA MNGT BOOK of KNOWLEDGE.

The three commonly used data models are: 1). Hierarchical 2). Network 3). Relational

Hierarchical: Tree structure (one parent, multiple children).

Network: Web structure (multiple connections).

Relational: Tables connected by keys (used in SQL databases).

Relational Database Modeling Diagram is also referred to as Entity Relationship Diagram (ERD). An ERD is a visual representation   of how tables in a database are structured and connected to one another. There are typically three levels to an ERD and the three main components are:

1) Entities: Represent tables in a database (e.g., Customers, Orders).
2) Attributes: Represent columns within those tables (e.g., CustomerID, FirstName, LastName).
3) Relationships: Describe how entities are connected to one another, including one-to-one, one-to-many, and many-to-many relationships.
     
                                           Levels of ERD
Conceptual Data Model: is a representation of a system, made up of the composition of concepts, which are used to help interpret or simulate a subject that the model represents. CDM define and illustrate the highest-level relationships between different entities.
        
Logical Data Model: is a detail specific blueprint that describes how data is organized, structured, and related within a database, without specifying how it will be physically stored. It includes all entities, specifies attributes, primary/composite/foreign keys and normalizes the data.

Physical Data Model: presents the actual design blueprint of a relational database. it illustrates how data should be structured and related in a specific DBMS. Structured meaning it describes how tables, columns, data types, and constraints are defined. The Physical Data Model is also called the schema of the database. A quick tool for understanding or presenting ERDs is to reverse engineer the database.

Query rewriting and simplification techniques rearrange the query structure to reduce the complexity and improve performance, including methods like predicate pushdown and join reordering.

Predicate Pushdown: is a query optimization technique that allows a database to filter unnecessary data as early as possible, reducing the amount of data it needs to process.

Predicate: A condition used to filter data, such as WHERE amount > 1000.

Pushdown: Moving that filtering operation closer to where the data is retrieved.
   
    
Data integrity constraints, including domain constraints, ensure the accuracy and validity of data within a relational database. SQL operations such as 
SELECT, INSERT, UPDATE, and DELETE facilitate data retrieval and manipulation while adhering to these constraints. The following sections examine the 
definitions, purposes, and operational behavior of these statements and constraints. 

The syntax below uses these conventions:

[ ] indicates an optional component.

... indicates that additional definitions or options may be included.

Placeholder names such as table_name and column_name must be replaced with actual identifiers.
    
                                        SQL Sub-Languages 
                                              
Data Query Language (DQL): Retrieves and displays data from a database without modifying the stored records. Its primary command is SELECT, a SQL 
statement used to retrieve specific data, values, or calculated results from a database.
            
            SELECT statement Syntax
            
    SELECT ALL | COLUMN_NAME(S) | DISTINCT | DISTINCTROW | EXPRESSIONS
           
                            DQL Clauses in SQL Syntax Order (Following SELECT)
    
      FROM: Specifies the table or data source from which records are retrieved.
      WHERE: Filters individual rows based on specified conditions.
      GROUP BY: Groups rows that share common values in specified columns.
      HAVING: Filters grouped results based on specified conditions.
      ORDER BY: Sorts query results in ascending (ASC) or descending (DESC) order.
      LIMIT: Restricts the number of rows returned by a query.

    SELECT Column_Name                   SELECT Column_Name, Column_Name...       SELECT DISTINCT Column_Name
    FROM Table_Name;                     FROM Table_Name;                         FROM Table_Name;

    SELECT DISTINCTROW Column_Name       SELECT EXPRESSION1, EXPRESSION2...       SELECT Column_name | EXPRESSION AS 'Alias' 
    FROM Table_Name;                     FROM Table_Name;                         FROM Table_Name;
      
        An expression is a combination of values, column names, operators, or functions that SQL evaluates to produce a result.
     An expression can also consist of a single value or column name.

                                                    Examples
                                                    
                            Expression	                              Explanation
                            
                            100	                                      A fixed value
                            
                            quantityOrdered	                              Retrieves a column's value
                            
                            100 + 50	                              Calculates a result
                            
                            quantityOrdered * priceEach                   Multiplies two column values
                            
                            AVG(amount)                                   Calculates the average
                            
                            creditLimit > 50000	                      Evaluates a condition as true or false
                            

    To give a column a descriptive name use a column alias. An alias is a temporary name assigned to a column, 
    expression, or table within a SQL query to make it easier to reference or understand.
    
                            SELECT [column_name | expression ] AS 'descriptive_name'
                            FROM Table_name;
                            
    A table alias is a temporary name given to a table using AS or simply placing a letter, name, or `number` 
    after the table name.

                            SELECT [column_name | expression ]
                            FROM Table_Name AS Table_Alias;

    Once a table is assigned an alias, you can reference its columns using that alias followed by a period and 
    the column name. Use backticks (`), not single quotation marks ('), when using a number as an alias in MySQL.

                            SELECT `3`.Column_Name
                            FROM Table_Name AS `3`;
                            

                               Understanding the WHERE clause
      
    WHERE [column_name] [comparison_operator] [value_or_expression] AND, OR, NOT, BETWEEN, IN, LIKE, IS NULL  
      
    WHERE _______ = _______                                WHERE _______ <>/!=,<,>,<=,>= ___________ AND, OR, ETC

    The two blanks represent:

    First blank: Column name (the field you want to examine).
    Second blank: Value or expression (what you want to compare against).
    Comparison Operators: <>/!=, <, >, <=, >=.


Data Manipulation Language.


    Data Manipulation Language (DML): is a category of SQL commands used to retrieve, insert, update, and delete 
    data within database tables.
                                        
    INSERT: Adds new records (rows) to a table. Strings are enclosed '', Numbers are literal '', NULL provides missing value.

              Syntax                                                      Bulk Records Insert
      INSERT INTO table_name                                     INSERT INTO table_name (column1, column2, column3)       
           VALUES (value1, 'value2','value3');                   VALUES (value1, value2, value3);            

      Explaination.
      INSERT INTO: Tells SQL you want to add data.
      table_name: Identifies the table receiving the data.
      column1, column2, column3: Specify which columns will receive values.
      VALUES: Identifies the data being inserted.
      value1, value2, value3: The actual data being added.

                                Bulk Inserts From Another Table

      Definition: A bulk insert from another table allows you to copy multiple records from an existing table into
      another table using a single SQL statement.

      Instead of manually entering values, SQL can retrieve data from the source table and inserts it into the 
      destination table. This is performed through INSERT INTO ... SELECT

      Basic Syntax                                                                         Explanation
        INSERT INTO destination_table (column1, column2, column3)          INSERT INTO: Identifies the table receiving the records.
                                                                           destination_table: The table where the records will be
                                                                           added.   
        SELECT column1, column2, column3                                   SELECT: Retrieves the data you want to copy.
        FROM source_table;                                                 FROM: Identifies the table containing the original records.
                                                                           source_table: The table you're copying records from
    
        
UPDATE: Modifies existing records in a table.

      Basic Syntax                                                 Explanation
        UPDATE: table_name                       UPDATE: Specifies the table containing the records to modify.
        SET: column1 = value1,                   SET: Identifies the columns to update and assigns their new values.
             column2 = value2
        WHERE: condition;                        WHERE: Specifies which records should be updated.
        
WHERE: Specifies which records should be updated.

     Basic Syntax:                                          Syntax With Multiple Conditions:    
     
      SELECT: column1, column2                                  SELECT: column1, column2              
      FROM: table_name                                          FROM: table_name                      
      WHERE: condition;                                         WHERE: condition1                    
                                                                * AND condition2;                                  
                                                *(You can use AND, OR, or NOT to combine or reverse conditions.)            

    WHERE w/Subquery (Scalar Subquery):                                     Explanation                        
    SELECT: column1, column2               SELECT column1, column2: Specifies which columns to retrieve in the final results.
    FROM: table_name                       FROM table_name: Identifies the main table being queried.                        
    WHERE: column_name operator            WHERE column_name operator: Compares the specified column against the single value 
                                           returned by the subquery using a comparison operator (=, >, , >=, <=, <>).
         (SELECT: column_name              SELECT column_name: Specifies the column or expression from which the subquery 
                                           retrieves a single value.
          FROM: another_table              FROM another_table: Identifies the table being searched by the subquery. This can 
                                           also be the same table used in the main query.                            
          WHERE condition);                WHERE condition: Filters records within the subquery before its result is returned 
                                           to themain query.                                
                                                                    
                                                                                                                           
    WHERE W/ an IN Subquery                                                 Explanation  
    SELECT: column1, column2              SELECT column1, column2: Specifies which columns to retrieve in the final results.
    FROM: table_name                      FROM table_name: Identifies the main table being queried.
    WHERE: column_name                    WHERE column_name IN: Checks whether the specified column contains a value matching any 
      IN                                  value returned by the subquery.
       (SELECT: column_name               SELECT column_name: Specifies which column the subquery retrieves values from.
        FROM: another_table               FROM another_table: Identifies the table being searched by the subquery.
        WHERE condition);                 WHERE condition: Filters the records within the subquery before their values are 
                                          compared with the main query.
       

    WHERE W/an EXISTS Subquery                                             Explanation
    SELECT: column1, column2              SELECT column1, column2: Specifies which columns to retrieve in the final results.
    FROM: table_name                      FROM table_name: Identifies the main table being queried.
    WHERE EXISTS                          EXISTS: Returns TRUE if subquery finds at least one matching row, FALSE if it finds none. 
          (SELECT: 1                      Specifies the constant number 1. It does not retrieve data from a particular column.
           FROM: Table2                   FROM table2: Identifies the table being searched.
           WHERE table2.column_name       WHERE table2.column_name = table1.column_name: Checks for matching records between tables.
                 =
                 table1.column_name);
                                          SELECT 1 does not mean "select one record." It means selecting the constant value 1 for
                                          each qualifying row. When used with EXISTS, the actual value is irrelevant because SQL is
                                          only checking whether a matching record exists. You could replace SELECT 1 with SELECT *
                                          or SELECT customerNumber, and the EXISTS condition would behave the same way

                 
                 
  DELETE: Permanently removes all or selected records matching the criteria given in a where clause from a table.
                  
    Basic Syntax                                                            Explanation

    DELETE FROM [table_name]                                  DELETE FROM: Specifies the table from which records will be deleted.
    WHERE [column_name] [comparison_operator] [value];        WHERE: Specifies the condition that determines which rows will be 
                                                              deleted.
                                                              Comparison Operator: Defines how the column value is evaluated against
                                                              the specified value.
    
    DELETE W/O WHERE CLAUSE                                   Omitting the WHERE clause deletes all rows from the specified table
                                                              while preserving its structure.
    DELETE FROM [TABLE_NAME]                                  DELETE FROM: Specifies the table from which records will be deleted.

    * TRUNCATE can also be used to delete all rows from a database But TRUNCATE is a Data Definition Language and does not work
    with operators.

Transaction Control Language.

    Transaction Control Language (TCL) is a category of SQL commands used to manage database transactions, ensuring data integrity
    and controlling whether changes are permanently saved or reversed.

    Main TCL Commands

    SET TRANSACTION: Configures transaction properties, such as the isolation level.
    
    COMMIT: Permanently saves changes made during the current transaction.

    ROLLBACK: Reverses changes made during the current transaction that have not been committed.

    SAVEPOINT: Establishes a point within a transaction to which changes can be partially rolled back.

    ROLLBACK TO SAVEPOINT: Reverses changes made after a specified savepoint without reversing the entire transaction.

START TRANSACTION.

    Basic Syntax                                                            Explanation
    START TRANSACTION;                                      START TRANSACTION: Begins a new transaction.

    Alternative
    BEGIN [WORK];                                           BEGIN: Alternative statement for starting a transaction
                                                            WORK: Optional keyword used with BEGIN
    
    Full Syntax
    START TRANSACTION                                       START TRANSACTION: Begins a new transaction.
    [WITH CONSISTENT SNAPSHOT | READ WRITE | READ ONLY];    WITH CONSISTENT SNAPSHOT: Establishes a consistent view of data for
                                                            supported InnoDB transactions.
                                                            READ WRITE: Allows the transaction to read and modify data.
                                                            READ ONLY: Restricts modifications to ordinary database tables.
                                                           
    
COMMIT.

    Basic Syntax                                                   Explanation
    COMMIT;                               Permanently saves all changes made during the current transaction
                                          making those modifications available to other database sessions.
    
    Full Syntax
    COMMIT [WORK]                         COMMIT: Permanently saves the current transaction.
                                          [WORK]: Optional keyword that does not change the operation.
    [AND [NO] CHAIN]                      [AND CHAIN]: Commits the current transaction and immediately begins another transaction.
                                          [AND NO CHAIN]: Commits without automatically starting another transaction.
    [[NO] RELEASE];                       [RELEASE]: Ends the current client connection after committing.
                                          [NO RELEASE]: Keeps the connection open after committing.
                                                  
ROLLBACK.                                 

    Basic Syntax                                                  Explanation 
    ROLLBACK;                             Reverses changes made during the current transaction that have not been committed,
                                          restoring the affected data to its previous committed state.

    Full Syntax
    ROLLBACK [WORK]                       ROLLBACK: Reverses uncommitted modifications. [WORK]: Optional keyword.
    [AND [NO] CHAIN]                      [AND CHAIN]: Rolls back the current transaction and immediately begins another.
                                          [AND NO CHAIN]: Rolls back without automatically beginning another transaction.
    [[NO] RELEASE];                       [RELEASE]: Ends the client connection after rolling back.
                                          [NO RELEASE]: Keeps the connection open.

SAVEPOINT.

    Basic Syntax                                                 Explanation
    SAVEPOINT [savepoint_name];          Establishes a named point within an active transaction, allowing subsequent modifications
                                         to be reversed without rolling back the entire transaction.
                                         [savepoint_name]: Identifies the savepoint for later reference.
    Example
    START TRANSACTION;

    UPDATE Employees                     
    SET Salary = 60000                   Updates the employee's salary.
    WHERE Employee_ID = 105;

    SAVEPOINT Salary_Update;             Creates a savepoint.

    UPDATE Employees                     
    SET Department = 'IT'                Updates the employee's department.
    WHERE Employee_ID = 105;
    
ROLLBACK TO SAVEPOINT.

    Basic Syntax                                                          Explanation
    ROLLBACK TO SAVEPOINT [savepoint_name];            Reverses modifications made after a specified savepoint without terminating
                                                       the current transaction or reversing changes made before that savepoint.
                                                       [savepoint_name]: Identifies the savepoint for later reference.

    Full Syntax
    ROLLBACK [WORK] TO [SAVEPOINT] [savepoint_name];   ROLLBACK: Reverses uncommitted modifications.
                                                       [WORK] means you can include or omit the word WORK.
                                                       TO: Specifies that the rollback should return to a particular savepoint.
                                                       [SAVEPOINT] means you can include or omit the word SAVEPOINT.
                                                       savepoint_name: Required user-defined identifier specifying an existing
                                                       savepoint.
RELEASE SAVEPOINT.

    Basic Syntax                                                            Explanation                                    
    RELEASE SAVEPOINT [savepoint_name];                Removes a previously established savepoint from the current transaction
                                                       without committing or reversing any modifications.
                                                       savepoint_name: Required user-defined identifier specifying an existing
                                                       savepoint 
    Example.
    START TRANSACTION;
    UPDATE Employees                                   
    SET Salary = 60000                                 Updates the employee's salary.
    WHERE Employee_ID = 105;
    
    SAVEPOINT Salary_Update;                           Creates a savepoint.
            
    RELEASE SAVEPOINT Salary_Update;                   Removes the savepoint and permanently saves the salary modification.
    COMMIT;                                            Permanently saves the salary modification.

SET TRANSACTION.

    Basic Syntax                                                      Explanantion
    SET TRANSACTION;                            SET TRANSACTION Configures transaction properties, including isolation levels and 
                                                access modes, to control how transactions interact with database data.

    Full Syntax                                                       Explanantion
    SET [GLOBAL | SESSION] TRANSACTION          SET TRANSACTION Configures transaction properties, including isolation levels and 
                                                access modes, to control how transactions interact with database data.             
                                                [GLOBAL]: Applies the settings to subsequent database sessions.
                                                [SESSION]: Applies the settings to subsequent transactions within the current session
    {
        ISOLATION LEVEL
    {
          READ UNCOMMITTED |                    READ UNCOMMITTED: Allows transactions to read changes that other transactions have
                                                not committed.
          READ COMMITTED |                      READ COMMITTED: Allows transactions to read committed data.
          REPEATABLE READ |                     REPEATABLE READ: Maintains consistent results for repeated nonlocking reads within
                                                the same transaction.
          SERIALIZABLE                          SERIALIZABLE: Provides the strictest isolation level by imposing additional 
                                                restrictions on concurrent transactions.
    }
    |
        READ WRITE |                            READ WRITE: Permits reading and modifying data.
        READ ONLY                               READ ONLY: Restricts modifications to ordinary database tables.
    };

SET AUTOCOMMIT

    Basic Syntax                                                  Explanation  
    SET autocommit = {0 | 1};               The SET autocommit statement controls whether SQL transactions are automatically
                                            committed or require manual confirmation using the COMMIT command.
   
                                            SET: Assigns a value to a system variable.
                                            autocommit: Controls automatic transaction commits.
                                            0: Disables automatic commits, requiring COMMIT to save changes permanently.
                                            1: Enables automatic commits, saving each successful statement automatically.
     Example.
     SET autocommit = 0;                    0: Disables automatic commits, requiring COMMIT to save changes permanently.

     UPDATE Employees
     SET Salary = 70000                     Updates Employee Salary
     WHERE Employee_ID = 105;

     COMMIT;                                Permanently saves the salary modification.

     SET autocommit = 1;                    1: Enables automatic commits, saving each successful statement automatically. 


Data Control Language

        Data Control Language is a category of SQL commands used to manage database security by granting and revoking user 
      permissions to access and manipulate database objects.


GRANT 
     
      Basic Syntax                                          Explanation
        GRANT privilege_type                  GRANT: Assigns database privileges.
                                              privilege_type: Specifies the permission being granted.
        ON database_name.table_name           ON: Identifies the database object receiving the permission.
                                              database_name: Specifies the database containing the object.
                                              table_name: Identifies the table.
        TO 'username'@'host';                 TO: Identifies the recipient of the privileges.
                                              username: Specifies the database user.
                                              host: Specifies the host from which the user connects.
      
      Privilege_Types: SELECT, INSERT, UPDATE, DELETE, ALL | * [PRIVILEDGES], USAGE.
          
      Privilege Levels                                     Explanation
      Global (*_*):permissions across the entire MySQL server, potentially affecting all databases and their objects.
          EX. GRANT <privilege>
              ON *_*           
              TO 'user'@'hosts';
              
      Database (mydb.*): permissions within a specific database, applying to its tables and other supported database objects. 
          EX. GRANT <privilege>
              ON mydb.*
              TO 'user'@'hosts';

      Table (mydb.tbl): permissions for a specific table, allowing authorized operations such as SELECT, INSERT, UPDATE, and DELETE.
          EX. GRANT <privilege>
              ON mydb.tbl
              TO 'user'@'hosts';
                              
      Column: permissions for specific columns within a table, restricting which columns a user can access or modify.
          EX. GRANT SELECT (Column1,column2)
              UPDATE (column2)
              ON mydb.tbl
              TO 'user'@'host';
                              
      Stored Procedure: permissions to execute, modify, or manage stored procedures and functions within a database.
          EX. GRANT EXECUTE
              ON PROCEUDRE mydb.proc_name
              TO 'user'@'host';
              
      Stored Function: permissions to invoke/execute the function.
          EX. GRANT EXECUTE
              ON FUNCTION mydb.func_name
              TO 'user'@''host';

      Proxy: Allow one MySQL user account to act on behalf of another account, using the privileges associated with the proxied account
          EX. GRANT PROXY  
              ON 'proxied'@'host'
              TO 'proxy'@'host';
                                                    
REVOKE
       
       Basic Syntax                                         Explanantion
         REVOKE privilege_type                 REVOKE: Removes database privileges.
                                               privilege_type: Specifies the permission being revoked.
         ON database_name.table_name           ON: Identifies the database object affected.
                                               database_name: Specifies the database.
                                               table_name: Identifies the table.
         FROM 'username'@'host';               FROM: Identifies the user or role losing the privileges.
                                               username: Specifies the database user
                                               host: Specifies the user's connection host.

Account Management Statements

          Account Management Statements are a category of Database Administration Statements used to create, modify, and remove 
        database user accounts through commands such as CREATE USER, ALTER USER, and DROP USER.
  
CREATE USER

      The CREATE USER statement creates a new database user account, allowing authentication credentials and account settings to be
    established

       Basic Syntax                                                                Explanation
         CREATE USER [IF NOT EXISTS] 'username'@'host'      The CREATE USER statement creates a new database user account
                                                            IF NOT EXISTS: Optional clause that prevents an error if the specified 
                                                            account already exists, producing a warning instead.
                                                            username: Specifies the name of the new user account.
                                                            @'host': Specifies the host from which the user is permitted to connect.
         IDENTIFIED BY 'password';                          IDENTIFIED BY: Specifies the authentication password for the account.
                                                            password: Defines the password assigned to the user.

DROP USER

        The DROP USER statement permanently removes an existing database user account and its associated privileges from the MySQL
      server.

          Basic Syntax                                                              Explanation
            DROP USER [IF EXISTS] 'username'@'host';         DROP USER: Removes the specified database user account.
                                                             IF EXISTS: Optional clause that prevents an error if the specified 
                                                             user account does not exist.
                                                             username: Identifies the user account to be removed.
                                                             host: Specifies the host associated with the user account
         
ALTER USER

         The ALTER USER statement Modifies an existing user's account settings,including its password, authentication settings, and  
        account status.

          Basic Syntax                                                         Explanation
            ALTER USER 'username'@'hostname'              ALTER USER: Specifies the existing user account to modify.
                                                          'username': Identifies the user account.
                                                          'hostname': Specifies the host from which the user connects.
            IDENTIFIED BY 'new_password';                 IDENTIFIED BY: Specifies the new password for the account.
                                                          'new_password': Represents the new password assigned to the user.

          Lock a User Account
            ALTER USER 'username'@'hostname'
            ACCOUNT LOCK;                                 Prevents the user from accessing the database through that account.

          Unlock a User Account
            ALTER USER 'username'@'hostname'
            ACCOUNT UNLOCK;                               Restores the account's ability to authenticate.

          Require a Password Change
            ALTER USER 'username'@'hostname'
            PASSWORD EXPIRE;                              Marks the user's password as expired, requiring a password change.
                                                          
        
Data Definition Language

        Data Definition Language (DDL) is a category of SQL commands used to define and manage database structures, including 
      databases, tables, indexes, views, triggers, stored procedures, and functions.. Its primary commands include CREATE, 
      ALTER, DROP, TRUNCATE, and RENAME.Since we've already covered CREATE USER in the Account Management section, we'll exclude 
      it here and focus on database structures.

CREATE DATABASE.

      CREATE DATABASE creates a new database that can contain tables, views, procedures, and other database objects.

      Basic Syntax                                                       Explanation
        CREATE DATABASE database_name;                    CREATE DATABASE: Creates a new database.
                                                          database_name: Specifies the name of the database.must be replaced 
                                                          with 
                                                          actual identifiers.
                                                        
      Full syntax                                                         Explanation
        CREATE DATABASE [IF NOT EXISTS] database_name     CREATE DATABASE: Creates a new database.
                                                          IF NOT EXISTS: Prevents an error if the database already exists.
                                                          database_name: Specifies the name of the database
        [DEFAULT CHARACTER SET character_set_name]        CHARACTER SET: Defines the character encoding used by default.
        [DEFAULT COLLATE collation_name];                 COLLATE: Defines the default rules for comparing and sorting character 
                                                          data.

CREATE TABLE.

          CREATE TABLE creates a new table within a database, defining its columns, data types, constraints, and optional storage 
        properties.

     Basic Syntax                                                      Explanation
          CREATE TABLE table_name                    CREATE TABLE: Creates a new table.
                                                     table_name: Specifies the table's name.
            (column1 datatype,                       column (x3): Defines a column within the table.      
                                                     datatype (x3): Specifies the type of data the column stores.
             column2 datatype, column3 datatype);
        
     Full Syntax                                                        Explanation
        CREATE TABLE [IF NOT EXISTS] table_name           CREATE TABLE: Creates a new table.
                                                          IF NOT EXISTS: Prevents an error if the table already exists.
                                                          table_name: Specifies the table's name.
         (column1 datatype [NOT NULL] [DEFAULT value],    column: Defines a column within the table.
                                                          datatype: Specifies the type of data the column stores.
                                                          NOT NULL: Prevents the column from containing NULL values.
                                                          DEFAULT: Assigns a default value when none is provided.
          column2 datatype [UNIQUE],                      ...... UNIQUE: Prevents duplicate values in the specified column.
          column3 datatype,                               ......
         [PRIMARY KEY (column1)],                         PRIMARY KEY: Uniquely identifies each row.
         [FOREIGN KEY (column3)                           FOREIGN KEY: Establishes a relationship with another table.
          REFERENCES referenced_table(column_name)])      REFERENCES: Identifies the referenced table and column.
         [ENGINE = engine_name];                          ENGINE: Specifies the table's storage engine.

    EX.This statement creates a junction table, Its purpose is to establish a many-to-many relationship between students & 
    courses.
    
      CREATE TABLE Student_Course                           Creates a table named Student_Course.           
      (S_ID INT NOT NULL, C_ID INT NOT NULL,            	Creates an integer column for the student/course ID. It cannot be 
                                                            empty.
      PRIMARY KEY (S_ID, C_ID),                             Creates a composite primary key using both columns.
      FOREIGN KEY (S_ID) ,                                  Identifies S_ID as a foreign key. 
                 REFERENCES Students (Student_ID)           Connects S_ID to Student_ID in the students table.           
      FOREIGN KEY (C_ID)                                    Identifies C_ID as a foreign key.
                 REFERENCES Course (Course_ID)              Connects C_ID to Course_ID in the Course table.
      Engine = InnoDB);                                     Default engine; supports transactions, foreign keys, and row-level 
                                                            locking.                                       
CREATE INDEX

      Create Index creates an index on one or more table columns to improve data retrieval performance. An INDEX is a seperate, 
    sorted data structure built from one or more columns of a table so the database can locate matching rows without scanning 
    every 
    row in a table.

    Basic Syntax                                                        Explanation
    CREATE INDEX index_name                          CREATE INDEX: Creates a new index.
                                                     index_name: Specifies the index name.
    ON table_name (column_name);                     ON: Identifies the table receiving the index.
                                                     table_name: Specifies the existing table.
                                                     column_name: Identify the column included in the index.

    Full Syntax                                                 Explanantion
    CREATE [UNIQUE] INDEX index_name                 CREATE INDEX: Creates a new index.
                                                     UNIQUE: Prevents duplicate combinations of indexed values.
                                                     index_name: Specifies the index name.
    ON table_name (column1, column2, ...);           ON: Identifies the table receiving the index.
                                                     table_name: Specifies the existing table
                                                     column1, column2: Identify the columns included in the index.

CREATE VIEW

       CREATE VIEW creates a virtual table based on the results of a SQL query.

     Basic Syntax                                                             Explanation
      CREATE VIEW view_name                          CREATE VIEW: Creates a new view.
                                                     view_name: Specifies the view name.
         AS                                          AS: Introduces the query defining the view.
      SELECT column1, column2                        SELECT: Specifies the data returned by the view.
      FROM table_name;                               FROM: Identifies the source table.


     Full Syntax                                          Explanation
       CREATE [OR REPLACE] VIEW view_name        CREATE VIEW: Creates a new view.
                                                 view_name: Specifies the view name.  
          AS                                     AS: Introduces the query defining the view
       SELECT column1, column2, ...              SELECT: Specifies the data returned by the view.
       FROM table_name                           FROM: Identifies the source table.
       [WHERE condition]                         WHERE: Optionally filters the returned rows.
       [WITH CHECK OPTION];                      WITH CHECK OPTION: Restricts modifications through an updatable view to rows 
                                                 satisfying its conditions.

CREATE TRIGGER

          CREATE TRIGGER creates a database trigger that automatically executes when a specified event occurs on a table.

    Basic Syntax                                                             Explanation 
      CREATE TRIGGER trigger_name                      CREATE TRIGGER: Creates a new trigger.
                                                       trigger_name: Specifies the trigger name.
      BEFORE INSERT                                    BEFORE: Executes the trigger before the event.
                                                       INSERT: Activates the trigger when rows are inserted.
          ON table_name                                ON: Identifies the table associated with the trigger.
      FOR EACH ROW                                     FOR EACH ROW: Executes the trigger separately for each affected row.
      SET NEW.column_name = value;                     SET: assigns or changes a value.
                                                       NEW.column_name refers to the new row's column value.
                                                       value: specifies the value to assign.

    Full Syntax                                                              Explanation
      CREATE TRIGGER trigger_name                      CREATE TRIGGER: Creates a new trigger.
                                                       trigger_name: Specifies the trigger name. 
      {BEFORE | AFTER} {INSERT | UPDATE | DELETE}      BEFORE: Executes the trigger before the event.
                                                       AFTER: Executes the trigger after the event.
                                                       INSERT: Activates the trigger when rows are inserted.
                                                       UPDATE: Activates the trigger when rows are updated.
                                                       DELETE: Activates the trigger when rows are deleted.
      ON table_name                                    ON: Identifies the table associated with the trigger.
      FOR EACH ROW                                     FOR EACH ROW: Executes the trigger separately for each affected row.
      trigger_statement;                               trigger_statement: Specifies the SQL statement executed by the trigger.
      
CREATE PROCEDURE

      CREATE PROCEDURE creates a stored procedure containing SQL statements that can be executed repeatedly by calling the 
      procedure.

    Basic Syntax                                                             Explanation
      CREATE PROCEDURE procedure_name()                CREATE PROCEDURE: Creates a stored procedure.
                                                       procedure_name: Specifies the procedure name.
      SELECT *                                         SELECT: Retrieves data from a database table.
                                                       * (Asterisk)	Selects all columns from the specified table.
      FROM table_name;                                 Identifies the name of the table containing the data.
                                                       
    Full Syntax                                                              Explanation
      CREATE PROCEDURE procedure_name                  CREATE PROCEDURE: Creates a stored procedure. 
                                                       procedure_name: Specifies the procedure name.
      ([IN | OUT | INOUT] parameter_name datatype)     IN: Defines an input parameter.
                                                       OUT: Defines an output parameter.
                                                       INOUT: Defines a parameter used for both input and output.
                                                       parameter_name: Specifies the parameter identifier.
                                                       datatype: Defines the parameter's data type.
      BEGIN                                            BEGIN: Starts a block of SQL statements.
      SQL_statement1;                                  .....
      SQL_statement2;                                  .....
      END;                                             END: Ends the statement block.

CREATE FUNCTION

    CREATE FUNCTION creates a stored function that performs an operation and returns a value.

      Basic Syntax                                               Explanation
      CREATE FUNCTION function_name()         CREATE FUNCTION: Creates a stored function.
                                              function_name: Specifies the function name.
      RETURNS INT                             RETURNS: Declares the return data type.
      DETERMINISTIC                           DETERMINISTIC: Declares that the function produces the same result for the same 
                                              inputs.
      RETURN 1;                               RETURN: Returns the function's result.

      Full Syntax                                                 Explanation
      CREATE FUNCTION function_name           CREATE FUNCTION: Creates a stored function.
                                              function_name: Specifies the function name.
      ([parameter_name datatype, ...])        parameter_name: Defines an input parameter.
                                              datatype: Specifies the parameter's data type.
      RETURNS return_datatype                 RETURNS: Declares the return data type.
                                              return_datatype: Specifies the type of value returned.
      [DETERMINISTIC]                         DETERMINISTIC: Declares that the function produces the 
                                              same result for the same for the same inputs.
      BEGIN                                   BEGIN / END: Encloses multiple statements.
      SQL_statement;                          
      RETURN expression;                      RETURN: Returns the function's result.
                                              expression: Specifies the value or calculation returned.
      END;

CREATE EVENT

        CREATE EVENT creates a scheduled database event that executes SQL statements at a specified time or interval.

          Basic Syntax                                                    Explanation
      CREATE EVENT event_name                                 CREATE EVENT: Creates a scheduled event.
                                                              event_name: Specifies the event name.
      ON SCHEDULE AT CURRENT_TIMESTAMP + INTERVAL 1 DAY       ON SCHEDULE: Defines when the event executes.
      DO                                                      DO: Introduces the SQL statement executed by the event.
      DELETE FROM table_name                                  DELETE FROM: Specifies the table from which rows will be deleted.
      WHERE column_name IS NULL;                              WHERE: Specifies the condition that determines which rows are
                                                              deleted
                                                              column_name: Identifies the column being evaluated.
                                                              IS NULL: Checks whether the specified column contains a NULL value.

          Full Syntax                                                      Explanation
      CREATE EVENT event_name                                 CREATE EVENT: Creates a scheduled event.
                                                              event_name: Specifies the event name.
      ON SCHEDULE                                             ON SCHEDULE: Defines when the event executes.
      EVERY interval_value interval_unit                      EVERY: Specifies a recurring schedule.
                                                              interval_value: Defines the number of time units.
                                                              interval_unit: Specifies the time unit, such as DAY, HOUR, or
                                                              MINUTE.
      [STARTS start_time]                                     STARTS: Specifies when recurring execution begins.
      [ENDS end_time]                                         ENDS: Specifies when recurring execution stops
      DO                                                      DO: Introduces the SQL statement executed by the event.
      SQL_statement;

DATA INTEGRITY

        Data integrity refers to the accuracy, consistency, and validity of data stored within a database throughout its lifecycle.
    In relational databases, data integrity is maintained through constraints and rules that prevent invalid, inconsistent, or 
    unauthorized data modifications.

Data Integrity Constraints are rules that enforce data accuracy, consistency, and validity within a relational database. These 
constraints are classified as column-level or table-level constraints depending on where they are defined.

Column-level constraints are defined directly within a column's definition to enforce rules on the data stored in that column. The 
constraints are PRIMARY KEY, NOT NULL, NULL, UNIQUE, CHECK, REFERENCE, DEFAULT.

      Column Level Constraint                                   Explanation
     
      CREATE TABLE table_name                           ...........   
      (column1 INT PRIMARY KEY,                         Primary Key is the constraint assigned to column 1
      column2 VARCHAR(50) NOT NULL,                     NOT NULL is the constraint assigned to column 2
      column3 VARCHAR(100) UNIQUE,                      UNIQUE  is the constraint assigned to column 3
      column4 INT CHECK (column4 >= 0));                CHECK is the constraint assigned to column 4
                                                        (column4 >= 0) is the condition or rule the constraint
                                                        enforces on column 4.
                                                        
Column-level constraints are declared within individual column definitions, whereas table-level constraints are declared 
separately from column definitions and can enforce rules involving one or multiple columns.

      Table Level Constraint                                    Explanation
      
      CREATE TABLE table_name (
      column1 INT NOT NULL,                             Column level Constraint NOT NULL assigned to column1
      column2 INT,                                      INT is the assigned datatype accepted in this column
      column3 VARCHAR(50),                              VARCHAR () is the assigned datatype to column3 with a maximum of 50 various characters

      CONSTRAINT pk_table PRIMARY KEY (column1),        CONSTRAINT: Introduces a named constraint.
                                                        pk_table: constraint_name the specifies the name assigned to the constraint.
                                                        constraint_type: PRIMARY KEY which uniquely identifies rows using one or more columns.
      CONSTRAINT uq_table UNIQUE (column3),             CONSTRAINT: Introduces a named constraint.
                                                        uq_table: constraint_name the specifies the name assigned to the constraint.
                                                        UNIQUE:Prevents duplicate values or combinations of values.
      CONSTRAINT chk_table CHECK (column2 >= 0)         CONSTRAINT: Introduces a named constraint
                                                        chk_table: constraint_name the specifies the name assigned to the constraint.
                                                        CHECK: Enforces conditions involving one or more columns
                                                        (column2 >=0) is the condition or rule the constraint enforces on column 2.

There are several types of data integrity constraints enforced by a database. Domain, Entity, Referential, and User-Defined integrity constraints.

                                      Domain Integrity

Domain Integrity ensures that values stored within database columns comply with predefined data types, formats, ranges, and constraints. SQL data types 
help enforce these requirements. SQL includes several core data types commonly supported across database vendors. Database vendors are companies and 
organizations that develop, maintain, and provide database management systems (DBMS), such as MySQL, Microsoft SQL Server, Oracle Database, and 
PostgreSQL. These core data types will be explained in greater detail in the following sections.

      DATA TYPE                        MySQL Expression                          Explanation
      Numeric, Integral                       INT                       Any assigned numbers
      Character                               CHAR(n)                   Where n is the exact allocation of characters permitted in every row
      Variable Character                    VARCHAR(n)                  The length of characters can vary from row to row 
      Text                                    TEXT                      A small non-binary string
      Image                                   BLOB                      Binary Large Object
      Date/Time                      Date/Time/Timestamp/Year           Timestamp is precise
      NULL                                    NULL                      No Value
  
                                             Example
                                    CREATE TABLE Accounting_Info
                                           (CustomerNumber INT,
                                           TransactionDate DATE,
                                           CustomerName VARCHAR(100),
                                           ProductDescription TEXT,
                                    State CHAR(2));

Domain Integrity NOT NULL | DEFAULT. 

    NOT NULL constraint prevents the column from not having a value.           DEFAULT constraint populates a designated value when 
                                                                                no value is given.
      
      CREATE TABLE employees (                                                   CREATE TABLE employees (                                    
      employee_id INT NOT NULL AUTO_INCREMENT,                                   employee_id INT AUTO_INCREMENT PRIMARY KEY,
      first_name VARCHAR(50) NOT NULL,                                           first_name VARCHAR(50) DEFAULT 'Unknown',
      last_name VARCHAR(50) NOT NULL,                                            last_name VARCHAR(50) DEFAULT 'Not Provided',
      email VARCHAR(100) NOT NULL UNIQUE,                                        department VARCHAR(50) DEFAULT 'Unassigned',
      department VARCHAR(50) NOT NULL DEFAULT 'Unassigned',                      employment_status VARCHAR(20) DEFAULT 'Active',
      hire_date DATE NOT NULL,                                                   bonus DECIMAL(10,2) DEFAULT 500.00,
      PRIMARY KEY (employee_id));                                                notes VARCHAR(255) DEFAULT 'No additional information');

If no DEFAULT is defined, a column defaults to NULL unless there is a NOT NULL constraint. In this case, a value must be provided in an INSERT statement.
Other important notes are that Text values must be enclosed in single quotation marks. Numeric values generally do not require quotation marks.
TRUE and FALSE are represented internally as 1 and 0 in MySQL. CURRENT_DATE and CURRENT_TIMESTAMP provide dynamic defaults based on the current date or 
time. A default value must be compatible with the column's data type.

Key Takeaway: The DEFAULT property allows different columns to automatically receive predefined values, helping maintain 
consistency when specific values are omitted during data insertion.
                                                            
                                          Entity Integrity
                                                          
Entity Integrity is a relational database principle that ensures each row within a table is uniquely identifiable through a primary 
key that cannot contain NULL or duplicate values.

How Entity Integrity Works

      Entity integrity is enforced through two primary requirements:

      Uniqueness: Each primary key value must uniquely identify a row within the table.
      Non-Nullability: Primary key columns cannot contain NULL values.      
      
Primary key constraints are defined in the CREATE TABLE statement at either the column level or table level. A table can have only 
one primary key, which may consist of a single column or multiple columns, known as a composite primary key.

    Column Level Primary Key                                               Explanation
    CREATE TABLE table_name (                              CREATE TABLE: Creates a new table.
                                                           table_name: Specifies the table name.
    column1 datatype,                                      column1: Specifies the name of the column being defined within the table.
                                                           datatype: Specifies the type of data the column can store, such as INT, 
                                                           VARCHAR, or DATE.
    column2 datatype,
    PRIMARY KEY (column1)                                  PRIMARY KEY: Defines a constraint that uniquely identifies each row & 
                                                           prevents NULL values
                                                           (column1): Identifies the column assigned as the table's primary key
       );           

     Table Level Primary key                                                     Explanation
       CREATE TABLE employees (                               CREATE TABLE: Creates a new table.
                                                              employees: Specifies the table name.
       employee_id INT NOT NULL AUTO_INCREMENT,               employee_id: Identifies the column used as the primary key.
                                                              INT: Specifies the integer data type.
                                                              NOT NULL: Prevents NULL values.
                                                              AUTO_INCREMENT: Automatically generates numeric identifiers.
       first_name VARCHAR(50) NOT NULL,                       .....
       last_name VARCHAR(50) NOT NULL,                        .....
       email VARCHAR(100) UNIQUE,                             .....

       CONSTRAINT pk_employee PRIMARY KEY (employee_id));     CONSTRAINT: Introduces a named constraint.
                                                              pk_employee: Specifies the constraint name.
                                                              PRIMARY KEY (employee_id): Establishes the column as the table's 
                                                              primary key.
                                                              
     Composite Primary Key                                                       Explanation
        CREATE TABLE enrollments (                            CREATE TABLE: Creates a new table.
        student_id INT NOT NULL,                              .....
        course_id INT NOT NULL,                               .....
        enrollment_date DATE,                                 .....

        PRIMARY KEY (student_id, course_id));                 PRIMARY KEY: Defines a composite primary key that uniquely identifies 
                                                              each row using multiple columns.
                                                              (student_id, course_id): Establishes both columns as a combined 
                                                              unique identifier. Each 
                                                              combination must be unique, and neither column can contain NULL 
                                                              values.

MySQL provides the AUTO_INCREMENT attribute to automatically generate numeric values for new rows. When applied to a primary key column, it generates 
identifiers that typically increase by one each time a new row is inserted.

                          Entity Integrity    UUID Universal Unique Identifier

A UUID (Universally Unique Identifier) is a 128-bit identifier used to uniquely identify records or objects without relying on sequential numbering.
Unlike AUTO_INCREMENT, which generates sequential numeric values, UUIDs generate identifiers designed to be unique across different systems.
      
      Basic Syntax                                                       Explanation
      SELECT UUID()                                  SELECT: Retrieves the generated identifier.
                                                     UUID(): Generates a UUID.
      AS                                             AS: Assigns an alias to the resulting column.
      [alias_name];                                  [alias_name]: A user-defined name for the resulting column.

      Insert UUID Syntax W/Create Table                                  Explanation                                                   
        CREATE TABLE table_name (                    CREATE TABLE: Creates a new table in the database
                                                     table_name: Specifies the name of the table.
        id CHAR(36) PRIMARY KEY,                     id: Defines the column that stores the UUID. 
                                                     CHAR(36): Stores the UUID as a fixed-length, 36-character string.
                                                     PRIMARY KEY: Ensures each record has a unique, non-NULL identifier.
        column_name VARCHAR(100));                   column_name: Defines an additional column.
                                                     VARCHAR(100): Stores variable-length text containing up to 100 characters.
    
       INSERT INTO Table_name (                      INSERT INTO: Specifies the destination table.
       ID, Column_Name )                             id: Column designated to store the UUID.
                                                     column_name: Defines an additional column.
       VALUES (UUID(), 'value');                     UUID(): Generates a unique identifier for the new record.
                                                     value: Data inserted into the specified column.

      Create Table with UUID                                              Explanation
       CREATE TABLE table_name (                     CREATE TABLE: Creates a new table in the database
                                                     table_name: Specifies the name of the table.
       id CHAR(36) PRIMARY KEY DEFAULT (UUID()),     CHAR(36): Stores the 36-character UUID.
                                                     PRIMARY KEY: Uniquely identifies each record.
                                                     DEFAULT (UUID()): Automatically generates a UUID when an ID is not provided.
       column_name VARCHAR(100));                    column_name: Defines an additional column.
                                                     VARCHAR(100): Stores variable-length text containing up to 100 characters.

The probability of generating duplicate UUIDs is extremely low. In MySQL, the UUID() function generates a version 1 UUID using a 
timestamp (temporal uniqueness) and a computer node identifier (spatial uniqueness).

Important Distinction
Temporal uniqueness: Uses time-related information to distinguish identifiers generated at different times.
Spatial uniqueness: Uses node-related information to distinguish identifiers generated on different computers.

Technical clarification: Not all UUID versions use timestamps and node identifiers. The explanation specifically describes UUID 
version 1. Also, UUID uniqueness is not mathematically guaranteed, although collisions are expected to be extremely rare.

                               Entity Integrity: UNIQUE Constraints
                                 
Like primary keys, a UNIQUE constraint can apply to multiple columns, meaning that each combination of values must be unique. Unlike primary keys, 
UNIQUE constraints allow NULL values, and a table can have multiple UNIQUE constraints.

      Basic Syntax                                                             Explanation
        CREATE TABLE table_name (                                   CREATE TABLE: Creates a new table in the database.
                                                                    table_name: Specifies the name of the table.
        column1 datatype PRIMARY KEY,                               column1 datatype PRIMARY KEY: Defines a column as the table's primary key.
        column2 datatype NOT NULL,                                  column2 datatype NOT NULL: Defines a column that cannot contain NULL values
        column3 datatype UNIQUE,                                    column3 datatype: Defines an additional column, its data type and forces uniqueness.
        column4 datatype,                                           column4 datatype: Defines another column without additional constraints.
        CONSTRAINT constraint_name1 UNIQUE (column4),               CONSTRAINT: Optional keyword used to declare a named constraint.
                                                                    constraint_name1: User-defined name for the first constraint.
                                                                    UNIQUE (column4): Enforces uniqueness on a single column.
        UNIQUE (column5, column6)                                   Without CONSTRAINT or an Explicit Name enforces uniqueness on the specified column 
                                                                    or combination of columns.
        );

     Without CONSTRAINT (Named UNIQUE Keys)                                    Explanation
        CREATE TABLE Table_Name (                                   REATE TABLE: Creates a new table in the database.
        ....                                                        ......
        ....                                                        ......
        UNIQUE KEY unique_employee_email (Email),                   UNIQUE KEY: Optional keyword in MySQL when declaring a UNIQUE constraint on (email).
        UNIQUE KEY unique_employee_department (Employee_ID)         ......
        );
        
Adding a UNIQUE constraint to an existing table modifies its structure by enforcing unique values in a specified column. Any existing duplicate non
NULL values must be resolved before the constraint can be added.

    Adding a UNIQUE Constraint to an Existing Table                            Explanation
        ALTER TABLE table_name                                   ALTER TABLE: Modifies the structure of an existing table.
                                                                 table_name: Specifies the table to be modified.
        ADD CONSTRAINT constraint_name                           ADD CONSTRAINT: Adds a new constraint to an existing table, with CONSTRAINT serving as 
                                                                 an optional keyword for explicitly naming it.
                                                                 constraint_name: Specifies the user-defined name assigned to the constraint.
        UNIQUE (column_name);                                    UNIQUE: Enforces uniqueness by preventing duplicate non-NULL values.
                                                                 column_name: Specifies the column to which the UNIQUE constraint applies.
        
Removing a UNIQUE constraint from the Employees table removes the specified UNIQUE index, allowing duplicate email values unless another 
constraint prevents them.

    Removing a UNIQUE Constraint                                               Explanation
        ALTER TABLE table_name                                    ALTER TABLE: Modifies the structure of an existing table.
                                                                  table_name: Specifies the table to be modified.
        DROP INDEX index_name;                                    DROP INDEX: Removes the specified index from the table.

Key distinction: UNIQUE controls whether values can be repeated. NOT NULL controls whether values must be provided. Combining both constraints requires 
each row to contain a non-NULL, unique value.

                                        Referential Integrity

Referential integrity is a data integrity constraint that ensures relationships between tables remain consistent and valid by requiring foreign key 
values to reference existing primary or unique key values in a related table, or contain NULL when permitted.

Key Components

    Primary Key (PK): Uniquely identifies each record in a table.
    Foreign Key (FK): Establishes a relationship between tables by referencing a primary or unique key in another table.
    FOREIGN KEY Constraint: Enforces referential integrity by preventing operations that would violate the relationship 
    between tables.    
        
How Referential Integrity Operates

    INSERT:The INSERT statement adds records to a table. A FOREIGN KEY constraint prevents inserting a non-NULL foreign key 
    value that does not exist in the referenced parent table. 
    
               General Syntax                                               Explanation 
               
    INSERT INTO child_table                    INSERT INTO child_table: Specifies the child table receiving the new record.   
    (column1, foreign_key_column)              (column1, foreign_key_column): Identifies the columns receiving values
    VALUES (value1, foreign_key_value);        VALUES (value1, foreign_key_value): Supplies the values to insert, including a 
                                               foreign key value that must reference an existing parent record.
      
    UPDATE: The UPDATE statement modifies existing records. FOREIGN KEY constraints prevent updates that would create invalid 
    relationships between tables. 

              General Syntax                                                Explanation
              
    UPDATE child_table                         UPDATE child_table: Specifies the child table containing records to modify.
    SET foreign_key_column = new_value         SET foreign_key_column = new_value: Assigns a new value to the foreign key 
                                               column. 
    WHERE condition;                           WHERE condition: Identifies which records to update.
    
    DELETE:The DELETE statement removes records from a table. FOREIGN KEY constraints can prevent deleting parent records 
    that are referenced by child records, depending on the configured referential action. 

              General Syntax                                                Explanation
              
    DELETE FROM parent_table             DELETE FROM parent_table: Specifies the parent table containing records to delete.  
    WHERE condition;                     WHERE condition: Identifies which records to remove.

    Deleting referenced parent records may be restricted or may trigger changes to related child records, depending on the 
    FOREIGN KEY constraint.
        
Referential Actions

    Referential Actions are rules associated with foreign key constraints that determine what happens to related records 
    in a child table when a referenced record in the parent table is updated or deleted. Referential actions help 
    maintain referential integrity by preventing invalid relationships between tables or automatically adjusting related 
    records.
    
    Referential actions are defined using two clauses:

      ON DELETE: Specifies what happens to related records in the child table when a referenced record in the parent table is 
      deleted.
      ON UPDATE: Specifies what happens to related records in the child table when a referenced key value in the parent table 
      is updated.

        Basic Syntax                                                        Explanation
        FOREIGN KEY (column_name)                      OREIGN KEY (column_name): Identifies the column in the child table 
                                                       that references a key in the parent table.
        REFERENCES parent_table(parent_column)         REFERENCES: Establishes the relationship between the child table and 
                                                       parent table.
                                                       parent_table: Specifies the parent table containing the referenced key.
                                                       parent_column: Identifies the referenced column in the parent table.
        ON DELETE action                               ON DELETE: Defines the action performed when a referenced parent 
                                                       record is deleted.
        ON UPDATE action;                              ON UPDATE: Defines the action performed when a referenced parent key 
                                                       is updated.
                                                       action: Specifies the referential action to apply, such as CASCADE, 
                                                       RESTRICT, SET NULL, or NO ACTION.

    RESTRICT: Prevents deletion or modification of a referenced record when related records exist.
    CASCADE: Automatically propagates deletions or updates to related records.
    SET NULL: Sets related foreign key values to NULL when the referenced record is deleted or updated, provided the columns 
    permit NULL.
    NO ACTION: In MySQL, operates like RESTRICT.

        Extended Synttax                                                        Explanation
    CREATE TABLE child_table (                                  CREATE TABLE child_table: Creates a new child table.
    column1 datatype PRIMARY KEY,                               column1 datatype PRIMARY KEY: Defines a column as the primary 
                                                                key.
    column2 datatype,                                           column2 datatype: Defines the column that will reference the 
                                                                parent table.
    column3 datatype,                                           column3 datatype: Defines an additional column.
    CONSTRAINT constraint_name                                  CONSTRAINT constraint_name: Assigns a name to the foreign key constraint.
    FOREIGN KEY (column2)                                       FOREIGN KEY (column2): Establishes column2 as the foreign key.
    REFERENCES parent_table(parent_column)                      REFERENCES parent_table(parent_column): Identifies the parent 
                                                                table and referenced column.
    ON DELETE {CASCADE | RESTRICT | SET NULL | NO ACTION}       ON DELETE: Determines how deleting a referenced parent record 
                                                                affects matching child records.
    ON UPDATE {CASCADE | RESTRICT | SET NULL | NO ACTION}       ON UPDATE: Determines how changing a referenced parent key 
    );                                                          affects matching child records.      
    

Key Distinction: Entity integrity ensures that each record is uniquely identifiable through its primary key, while 
referential integrity ensures that relationships between records in different tables remain valid.

Check Constraints 
    
    Check Constraint is a SQL integrity constraint used to enforce specific conditions on values stored in a database table.
    It ensures that data satisfies a defined rule before it is inserted or updated. CHECK constraints help maintain domain 
    integrity by restricting values to acceptable ranges, formats, or conditions. They can also enforce rules involving 
    multiple columns. CHECK constraints can be defined at two levels:

      Column-Level CHECK Constraint: Applies a condition to a single column.
      Table-Level CHECK Constraint: Applies a condition that can reference one or multiple columns within the same table.

    Column Level Check Constraint: is defined directly within a column declaration. It restricts the values that can be 
    stored in that particular column.
    
          General Syntax                                                Explanation
      CREATE TABLE table_name (                  CREATE TABLE table_name: Creates a new table with the specified name.
      column1 datatype                           column1 datatype: Defines the column receiving the constraint and its data 
                                                 type.
        CONSTRAINT constraint_name               CONSTRAINT constraint_name: Optionally assigns a name to the constraint.
        CHECK (condition) ENFORCED,              CHECK (condition): Defines the logical condition that the column's values 
                                                 must satisfy.
                                                 ENFORCED: Requires MySQL to enforce the constraint; enabled by default
      column2 datatype                           column2 datatype: Defines an additional column and its data type.
      );
        *This is a column-level constraint because it sits right inside the column1's definition before the comma.
        
   Table Level Check Constraint: is defined separately from individual column declarations. It can evaluate conditions 
   involving one or multiple columns within the same table.

         General Syntax                                                 Explanation
     CREATE TABLE table_name (               CREATE TABLE table_name: Creates a new table with the specified name. 
     column1 datatype,                       column1, column2, column3 datatype: Define the table's columns and their 
     column2 datatype,                       respective data types.
     column3 datatype,                       .....
     CONSTRAINT constraint_name              CONSTRAINT constraint_name: Optionally assigns a name to the constraint.
     CHECK (condition) ENFORCED              CHECK (condition): Defines a logical condition involving one or multiple columns.
     );                                      ENFORCED: Enables enforcement of the constraint; applied by default.
     * This table-level constraint is listed as its own entry and after all the columns finish their defintions.
     * CHECK: Constraint Enforcement.
     * ENFORCED: Evaluates and enforces the CHECK condition
     
  Disabling Check Constraint Enforcement. NOT ENFORCED: Defines the constraint without enforcing its condition.

        General Syntax                                                   Explanation
    ALTER TABLE table_name                        ALTER TABLE table_name: Identifies the existing table containing the CHECK 
                                                  constraint.   
    ALTER CHECK constraint_name NOT ENFORCED;     ALTER CHECK constraint_name: Identifies the CHECK constraint to modify.  
                                                  NOT ENFORCED: Disables enforcement of the specified CHECK constraint 
                                                  without removing it.

Adding CHECK Constraint to an Existing table:

    The ALTER TABLE statement allows CHECK constraints to be added to existing tables.

        General Syntax                                                  Explanation
    ALTER TABLE table_name                   ALTER TABLE table_name: Identifies the existing table to modify.
    ADD CONSTRAINT constraint_name           ADD CONSTRAINT constraint_name: Adds a constraint with the specified name.  
    CHECK (condition) ENFORCED;              CHECK (condition): Defines the logical condition that must be satisfied.
                                             ENFORCED: Enables enforcement of the constraint; applied by default.
  
ALTER TABLE Statements
  
       Alter Table statements allow us to modify the structure of an existing database table without recreating it manually.
       It allows users to add, modify, rename, or delete columns; manage constraints and indexes; rename tables; and change 
       certain table properties. Existing data is generally preserved, although some structural changes may modify or remove 
       data.

      General Syntax                                                     Explanation
      ALTER TABLE table_name             ALTER TABLE table_name: Identifies the existing table whose structure will be modified.
      alter_option1,                     alter_option: Specifies the structural modification to perform
      alter_option2,                     alter_option1, alter_option2: Allow multiple supported modifications within one 
      ....;                              statement, separated by commas....;
    
ADD COLUMN

      Adds one or more columns to an existing table.
  
        Basic Syntax                                                  Explanatinon
      ALTER TABLE table_name                 ALTER TABLE table_name: Identifies the existing table to be modified.
      ADD COLUMN column_name datatype        ADD COLUMN column_name datatype: Adds a new column with the specified name and data 
                                             type.       
      [constraints]                          [constraints]: Optional column constraints and attributes that define rules or 
                                             properties for the new column.
      [FIRST | AFTER existing_column];       [FIRST | AFTER existing_column]: Optionally positions the new column at the 
                                             beginning of the table or immediately after the specified existing column. 
                                          

MODIFY COLUMN 

    Changes an existing column's data type or definition without changing its name.
  
        Basic Syntax                                                                  Explanation
    ALTER TABLE table_name                                      ALTER TABLE table_name: Identifies the existing table to be 
                                                                modified.
    MODIFY COLUMN column_name new_datatype [constraints]        MODIFY COLUMN column_name new_datatype: Modifies the existing 
                                                                column's definition while retaining its name.
                                                                [constraints]: Optional column constraints and attributes 
                                                                that define rules or properties for the new column.
    [FIRST | AFTER existing_column];                            FIRST | AFTER existing_column: Optionally positions the new 
                                                                column at the beginning of the table or immediately after the 
                                                                specified existing column.                            

RENAME COLUMN

    Changes an existing column's name without changing its data type.
  
         Basic Syntax                                                                 Explanation
     ALTER TABLE table_name                                        ALTER TABLE table_name: Identifies the existing table to be 
                                                                   modified                                    
     RENAME COLUMN old_column_name TO new_column_name;             RENAME COLUMN old_column_name TO new_column_name: Renames the 
                                                                   specified column while preserving its existing definition.

CHANGE COLUMN

    Changes a column's name, definition, and position.

        Basic Syntax                                                                  Explanation
     ALTER TABLE table_name                                        ALTER TABLE table_name: Identifies the existing table to be 
                                                                   modified.        
     CHANGE COLUMN old_column_name new_column_name datatype        CHANGE COLUMN old_column_name new_column_name new_datatype: 
                                                                   Identifies the existing column, specifies its new name, and 
                                                                   defines its data type        
     [constraints]                                                 [constraints]: Optional column constraints and attributes 
                                                                   that define rules or properties for the new column.
     [FIRST | AFTER existing_column];                              [FIRST | AFTER existing_column]: Optionally positions the new
                                                                   column at the beginning of the table or immediately after the 
                                                                   specified existing column.    
                                                                
DROP COLUMN

    Removes an existing column from a table.

      Basic Syntax                                                    Explanation
    ALTER TABLE table_name                    ALTER TABLE table_name: Identifies the existing table to be modified.
    DROP COLUMN column1,                      DROP COLUMN column1, DROP COLUMN column2, DROP COLUMN column3: Removes multiple 
    DROP COLUMN column2,                      specified columns in a single statement.
    DROP COLUMN column3;

  * Removing columns can affect indexes, constraints, and database objects that depend on them.

    
ALTER TABLE: ADD CONSTRAINT

    Adds a new integrity constraint to an existing table.

      Basic Syntax                                                     Explanation
     ALTER TABLE table_name                     ALTER TABLE table_name: Identifies the existing table to be modified.
     ADD CONSTRAINT constraint_name             ADD CONSTRAINT constraint_name: Adds a new constraint with the specified name.
                                                Explicit naming is optional.
     CHECK (condition);                         CHECK (condition): Establishes a condition that the data must satisfy.
  

Adding a PRIMARY KEY Constraint

      General Syntax                                                 Explanation
    ALTER TABLE table_name                      ALTER TABLE table_name: Identifies the existing table to be modified.
    ADD CONSTRAINT constraint_name              ADD CONSTRAINT constraint_name: Adds a new constraint with the specified 
                                                name. Explicit naming is optional.                  
    PRIMARY KEY (column1);                      PRIMARY KEY (column1): Establishes the specified column as the table's 
                                                primary key.

   
Adding a UNIQUE Constraint 

            General Syntax                                             Explanation
     ALTER TABLE table_name                     ALTER TABLE table_name: Identifies the existing table to be modified.
     ADD CONSTRAINT constraint_name             ADD CONSTRAINT constraint_name: Adds a new constraint with the specified 
                                                name. Explicit naming is optional.
     UNIQUE (column1, column2);                 UNIQUE (column1, column2): Requires the combination of values across the 
                                                specified columns to be unique.
    
Adding a FOREIGN KEY Constraint 

      Adds a foreign key constraint to an existing table.

          General Syntax                                              Explanation
     ALTER TABLE child_table                    ALTER TABLE table_name: Identifies the child table to be modified.
     ADD CONSTRAINT constraint_name             ADD CONSTRAINT constraint_name: Adds a new constraint with the specified 
                                                name. Explicit naming is optional.
     FOREIGN KEY (column1)                      FOREIGN KEY (column1): Identifies the column establishing a relationship with 
                                                another table.
     REFERENCES parent_table (column2)          REFERENCES parent_table (column2): Identifies the referenced table and column.
     ON DELETE CASCADE                          ON DELETE CASCADE: Automatically deletes related child records when the 
                                                referenced parent record is deleted.                   
     ON UPDATE CASCADE;                         ON UPDATE CASCADE: Automatically updates related foreign key values when the 
                                                referenced parent key changes.


CREATE TABLE with a Foreign Key Constraint

      Creates a child table containing a foreign key that references a parent table.

        Basic Syntax                                                  Explanation
    CREATE TABLE child_table (                  CREATE TABLE child_table: Creates the child table containing the foreign key 
                                                relationship.
    column1 datatype,                           column1 datatype: Defines an additional column, its data type, and optional 
                                                constraints.
    foreign_key_column datatype,                foreign_key_column datatype: Defines the column containing values that 
                                                reference the parent table.
    FOREIGN KEY (foreign_key_column)            FOREIGN KEY (foreign_key_column): Identifies the child column participating in 
                                                the relationship.
    REFERENCES parent_table(parent_column)      REFERENCES parent_table(parent_column): Identifies the parent table and 
    );                                          referenced column.
   

ALTER TABLE DROP FOREIGN KEY

    Removes an existing foreign key constraint from a table.

        Basic Syntax                                                  Explanation
      ALTER TABLE child_table                   ALTER TABLE child_table: Identifies the table containing the foreign key 
                                                constraint.
      DROP FOREIGN KEY constraint_name;         DROP FOREIGN KEY constraint_name: Removes the specified foreign key constraint.
   
Query Foreign Key Constraints by Table

      Identifies foreign key constraints associated with a particular table

        Extended Syntax                                                Explanation
      SELECT                                          SELECT column_list: Retrieves information identifying the constraints.
      CONSTRAINT_NAME,                                ....
      TABLE_SCHEMA,                                   ....
      TABLE_NAME,                                     ....
      CONSTRAINT_TYPE                                 ....
      FROM INFORMATION_SCHEMA.TABLE_CONSTRAINTS       FROM INFORMATION_SCHEMA.TABLE_CONSTRAINTS: Accesses metadata describing 
                                                      constraints defined on database tables.
      WHERE TABLE_SCHEMA = 'database_name'            WHERE TABLE_SCHEMA = 'database_name': Specifies the database to examine.   
      AND TABLE_NAME = 'table_name'                   AND TABLE_NAME = 'table_name': Limits results to the specified table.  
      AND CONSTRAINT_TYPE = 'FOREIGN KEY';            AND CONSTRAINT_TYPE = 'FOREIGN KEY': Returns only foreign key constraints.
      
       * This is useful for identifying which foreign key constraints exist on a particular table.

                  
SQL Clauses: Sorting & Grouping | Filtering & Limiting | Conditional Operators

                                    
                                    Filtering, Grouping, and Sorting Data

ORDER BY

      Sorts query results in ascending/descending order based on one or more columns or expressions. It can also be combined with
      GROUP BY to sort grouped results. 

        Basic Syntax                                                  Explanation
      SELECT column1, column2                        SELECT column1, column2: Specifies the columns to retrieve.
      FROM table_name                                FROM table_name: Identifies the table containing the data.
      ORDER BY column1 [ASC | DESC];                 ORDER BY column1: Sorts the results according to the values in the 
                                                     specified column.
                                                     [ASC | DESC]: Optionally specifies ascending (ASC) or descending (DESC) 
                                                     order. Ascending is the default.

ORDER BY with GROUP BY

      Combines rows sharing specified values into groups, typically for aggregate calculations. The ORDER BY clause then sorts 
      the resulting groups.

        Extended Syntax                                                Explanation
      SELECT                                         SELECT column1, column2, aggregate_function(column3) AS alias_name: 
      column1,column2,                               Retrieves the grouping columns, calculates an aggregate value, and assigns 
      aggregate_function(column3) AS alias_name      an optional alias to the result
      FROM table_name                                FROM table_name: Specifies the table containing the data.       
      [WHERE condition]                              [WHERE condition]: Optionally filters individual rows before grouping.
      GROUP BY column1, column2                      GROUP BY column1, column2: Groups rows based on matching values across the 
                                                     specified columns
      [HAVING aggregate_condition]                   [HAVING aggregate_condition]: Optionally filters groups based on aggregate 
                                                     conditions.
      ORDER BY                                       ORDER BY column1 [ASC | DESC], alias_name [ASC | DESC]: Sorts the grouped 
      column1 [ASC | DESC],                          results by the specified column and calculated aggregate value.
      alias_name [ASC | DESC]
      [LIMIT number_of_rows];                        [LIMIT number_of_rows]: Optionally restricts the number of results 
                                                     returned.     
                                                     
HAVING Clause with Multiple Conditions

      The HAVING clause filters groups after they have been formed by the GROUP BY clause. It applies conditions to grouped
      records, typically using aggregate functions such as COUNT(), SUM(), AVG(), MIN(), and MAX().

      The HAVING clause is commonly used with GROUP BY to filter groups based on specified conditions. When GROUP BY is omitted, 
      HAVING can filter the result of an aggregate query as a whole.

        Extended Syntax                                                                     Explanation
      SELECT column1,                                                       SELECT column1, aggregate_function1(column2), 
       aggregate_function1(column2),                                        aggregate_function2(column3): Specifies the 
       aggregate_function2(column3)                                         grouping column and aggregate calculations 
                                                                            performed on each group.
      FROM table_name                                                       FROM table_name: Identifies the table containing 
                                                                            the records
      [WHERE condition]                                                     [WHERE condition]: Optionally filters individual 
                                                                            rows before grouping.
      GROUP BY column1                                                      GROUP BY column1: Groups records containing matching 
                                                                            values.
      HAVING aggregate_function1(column2) comparison_operator value1        HAVING aggregate_function1(column2) 
                                                                            comparison_operator value1: Establishes the first 
                                                                            condition used to filter grouped results.
      [AND | OR aggregate_function2(column3) comparison_operator value2]    [AND | OR aggregate_function2(column3) 
                                                                            comparison_operator value2]: Optionally introduces 
                                                                            an additional condition using AND to require both 
                                                                            conditions or OR to allow either condition
      [ORDER BY column1 [ASC | DESC]];                                      [ORDER BY column1 [ASC | DESC]]: Optionally sorts 
                                                                            the filtered results in ascending or descending      
                                                                            order.
                                                                            
      * Key Distinction: WHERE filters individual rows, GROUP BY organizes rows into groups, HAVING filters those groups, and
      ORDER BY sorts the resulting records.

                                      SQL: Filtering & Limiting

      Filtering and Limiting are SQL operations used to control which records appear in query results and how many records are 
      returned. The WHERE and HAVING clauses filter records based on specified conditions, while the LIMIT clause restricts the 
      number of records returned.

      These operations can be combined with GROUP BY, ORDER BY, aggregate functions, and subqueries to retrieve more specific 
      results.      

The WHERE clause filters individual records based on specified conditions before grouping or aggregation occurs. Only records 
  satisfying the conditions are included in subsequent query operations.

        General Syntax                                                     Explanation
      SELECT column1, column2, ...                   SELECT column1, column2, ...: Specifies the columns to retrieve.
      FROM table_name                                FROM table_name: Identifies the table containing the records.
      WHERE condition1                               WHERE condition1: Filters individual records based on the specified 
                                                     condition.
      [AND | OR condition2]                          [AND | OR condition2]: Optionally introduces additional conditions using
                                                     AND to require both conditions or OR to require at least one
      [ORDER BY column1 [ASC | DESC]]                [ORDER BY column1 [ASC | DESC]]: Optionally sorts the filtered records in 
                                                     ascending or descending order
      [LIMIT row_count];                             [LIMIT row_count]: Optionally restricts the number of records returned.

The HAVING clause filters grouped records based on specified conditions, commonly involving aggregate functions. Unlike WHERE, 
  which filters individual rows before grouping, HAVING evaluates conditions after groups have been formed.

        General Syntax                                                           Explanation
      SELECT column1, aggregate_function(column2)           SELECT column1, aggregate_function(column2):Specifies the grouping 
                                                            column and aggregate calculation to retrieve.                              FROM table_name                                       FROM table_name: Identifies the table containing the records.
      [WHERE condition]                                     [WHERE condition]: Optionally filters individual records before 
                                                            grouping.
      GROUP BY column1                                      GROUP BY column1: Groups records containing matching values.
      HAVING aggregate_function(column2)                    HAVING aggregate_function(column2) 
      comparison_operator value                             comparison_operator value: Filters groups according 
                                                            to the specified aggregate condition.
      [AND | OR aggregate_function(column3)                 [AND | OR aggregate_function(column3) 
      comparison_operator value2]                           comparison_operator value2]: Optionally introduces another condition 
                                                            using AND or OR.
      [ORDER BY column1 [ASC | DESC]]                       [ORDER BY column1 [ASC | DESC]]: Optionally sorts the filtered groups
      [LIMIT row_count];                                    [LIMIT row_count]: Optionally restricts the number of grouped 
                                                            results returned.

A subquery in the HAVING clause is a nested SELECT statement that provides a value or result used to filter groups. The outer 
  query groups records, and the subquery supplies information that helps determine which groups meet the specified condition.

       General Syntax                                                           Explanation
       
      SELECT column1, aggregate_function(column2)         SELECT column1, aggregate_function(column2): Specifies the grouping 
                                                          column and aggregate calculation returned by the outer query.     
      FROM table_name                                     FROM table_name: Identifies the table containing the outer query's 
                                                          records.
      [WHERE condition]                                   [WHERE condition]: Optionally filters individual records before 
                                                          grouping.
      GROUP BY column1                                    GROUP BY column1: Groups records containing matching values.
      HAVING aggregate_function(column2)                  HAVING aggregate_function(column2) comparison_operator: Compares 
      comparison_operator                                 each group's aggregate result against the value returned by the 
                                                          subquery.
      (
        SELECT aggregate_function(column3)                (SELECT aggregate_function(column3) FROM table_name2 [WHERE   
        FROM table_name2                                  condition]): Executes a nested query that returns a single aggregate 
        [WHERE condition]                                 value for comparison.                                 
      )
      [ORDER BY column1 [ASC | DESC]]                     [ORDER BY column1 [ASC | DESC]]: Optionally sorts the qualifying 
                                                          groups.
      [LIMIT row_count];                                  [LIMIT row_count]: Optionally restricts the number of groups returned.


The LIMIT clause restricts the maximum number of records returned by a SELECT query. It is commonly used with ORDER BY to 
  retrieve a specified number of records in a predictable order.

         General Syntax                                                      Explanation

      SELECT column1, column2, ...                 SELECT column1, column2, ...: Specifies the columns to retrieve.
      FROM table_name                              FROM table_name: Identifies the table containing the records.
      [WHERE condition]                            [WHERE condition]: Optionally filters records based on specified conditions.
      [ORDER BY column1 [ASC | DESC]]              [ORDER BY column1 [ASC | DESC]]: Optionally sorts records before 
                                                   applying the limit.
      LIMIT row_count;                             LIMIT row_count: Specifies the maximum number of records returned.
      

The OFFSET clause specifies how many records to skip before the LIMIT clause determines how many records to return. It is 
  commonly used for pagination, where query results are divided into smaller sets.

        General Syntax                                                       Explanation

      SELECT column1, column2, ...                 SELECT column1, column2, ...: Specifies the columns to retrieve.
      FROM table_name                              FROM table_name: Identifies the table containing the records.
      [WHERE condition]                            [WHERE condition]: Optionally filters records based on specified conditions.
      [ORDER BY column1 [ASC | DESC]]              [ORDER BY column1 [ASC | DESC]]: Optionally sorts records before limiting the 
                                                   results.          
      LIMIT row_count OFFSET offset_count;         LIMIT row_count OFFSET offset_count: Specifies the maximum number of records 
                                                   returned and the number of records skipped before retrieval begin.
                                                   
SQL: Conditional Operators

      Conditional operators are used in SQL to evaluate specified conditions and filter records based on whether those 
      conditions are satisfied. The LIKE and BETWEEN operators are commonly used with the WHERE clause to perform pattern 
      matching and range-based filtering.

The LIKE operator is used to search for specific patterns within character data. It allows records to be filtered based on 
partial or complete matches using wildcard characters. There are two wildcards used in conjunction with the LIKE operator:

      The percent sign (%) represents zero or more characters. Its placement determines where matching characters can appear.
      Pattern	    Meaning
      'A%'	      Begins with A
      '%A'	      Ends with A
      '%A%'	      Contains A anywhere
      'A%B'	      Begins with A and ends with B
      '%'	        Matches any non-NULL character string.
      
        Basic Syntax                                                Explanation
        
      SELECT column1, column2, ...               SELECT column1, column2, ...: Specifies the columns to retrieve.
      FROM table_name                            FROM table_name: Identifies the table containing the data.
      WHERE column_name [NOT] LIKE 'pattern';    WHERE column_name [NOT] LIKE 'pattern': Filters records whose specified column 
                                                 matches the defined character pattern.
                                                 
      LIKE with Multiple Conditions
                                                 
        Basic Syntax                                                Explanation
        
      SELECT column1, column2, ...            SELECT column1, column2, ... FROM table_name: Specifies the columns to retrieve 
      FROM table_name                         and identifies their source table.   
      WHERE column_name LIKE 'pattern1'       WHERE column_name LIKE 'pattern1': Evaluates records against the first character 
                                              pattern.
      OR column_name LIKE 'pattern2';         OR column_name LIKE 'pattern2': Includes records matching either the first or 
                                              second pattern. Using AND instead requires both conditions to be satisfied.
        
      The underscore (_) represents exactly one character when used with the LIKE operator. Its placement determines where that 
      single character can appear.
     
      Examples        Meaning
       'A_'      Begins with A, followed by one character.
       '_A'      Ends with A, preceded by one character.
       'A_B'     Begins with A, ends with B, with exactly one character between them.
       'A_ _'    Matches three-character values beginning with A. ( _ _ is shown to illustrate 3 places not to designate a space

BETWEEN | NOT BETWEEN Operator

     The BETWEEN operator filters records by determining whether a value falls within a specified range. The range includes both 
     the lower and upper boundary values. 

        Basic Syntax                                                     Explanation
        
      SELECT column1, column2, ...                   SELECT column1, column2, ...: Specifies the columns to retrieve. 
      FROM table_name                                FROM table_name: Identifies the table containing the data.
      WHERE column_name BETWEEN lower_value          WHERE column_name BETWEEN lower_value AND upper_value: Filters records
      AND upper value;                               whose column values fall within the specified range or not, including both
                                                     boundaries.
                or
                
      WHERE column_name NOT BETWEEN lower_value      WHERE column_name NOT BETWEEN lower_value AND upper_value:
      AND upper_value;                               Filters records whose values fall below the lower boundary or above the
                                                     upper boundary.

Combining LIKE and BETWEEN

      Both operators can be used within the same SQL query to apply multiple filtering conditions.LIKE evaluates patterns, while
      BETWEEN evaluates ranges. Both are conditional operators commonly used with WHERE to determine which records satisfy the
      specified filtering criteria.   

        General Syntax                                                    Explanation
        
      SELECT column1, column2, ...            SELECT column1, column2, ... FROM table_name: Specifies the columns to retrieve 
      FROM table_name                         and identifies their source table.
      WHERE column1 LIKE 'pattern'            WHERE column1 LIKE 'pattern': Filters records matching the specified character 
                                              pattern.
      AND column2 BETWEEN lower_value         AND column2 BETWEEN lower_value AND upper_value: Further restricts results to 
      AND upper_value;                        records whose values fall within the specified inclusive range.


Overview of SQL Functions. SQL functions are commonly used to perform calculations, manipulate text, convert data types, work 
with dates and times, summarize records, and transform query results.

Functions can be used within SQL statements such as SELECT, WHERE, HAVING, and ORDER BY, depending on the function and its 
purpose.
                                                 
                             Aggregate Functions and Operators
                                              
Aggregate Functions: Perform calculations across multiple rows and return a summarized result.

      Function	           Description
      COUNT()	    Counts the number of rows or non-NULL values.
      SUM()	      Calculates the total sum of numeric values.
      AVG()	      Calculates the arithmetic average of numeric values.
      MIN()	      Returns the smallest value.
      MAX()	      Returns the largest value.

      General Syntax                                              Explanation
      
      SELECT                                      SELECT aggregate_function(column_name) AS result_alias: Applies an aggregate  
      aggregate_function(column_name)             function to the specified column and assigns an optional alias to the
      AS result_alias                             resulting value.  
      FROM table_name                             FROM table_name: Identifies the table containing the records.
      [WHERE condition]                           [WHERE condition]: Optionally filters individual rows before aggregation.
      [GROUP BY column_name]                      [GROUP BY column_name]: Optionally groups records with matching values so 
                                                  aggregate calculations can be performed separately for each group. 
      [HAVING aggregate_condition];               [HAVING aggregate_condition]: Optionally filters grouped results based on 
                                                  aggregate calculations.

COUNT()
      General Syntax                                 Explanation                                        

      SELECT COUNT(*) ,                SELECT: Retrieves the specified data or expression.
                                       COUNT(): Aggregate function that counts records or non-NULL values.
                                       (*):	Counts all rows in the table, including rows containing NULL values.
      COUNT(field_name)                COUNT(): Aggregate function that counts records or non-NULL values.
                                       field_name	Specifies the column whose non-NULL values will be counted.
      FROM table_name;                 FROM	Specifies the table from which the data is retrieved.
                                       table_name	Name of the table being queried.
                                       
      *  COUNT(*) – Counts every row, regardless of whether individual columns contain NULL values.
         COUNT(field_name) – Counts only rows where the specified column contains a non-NULL value.
         
      
String Functions: Manipulate, modify, combine, or extract character-based data.

      Function    	        Description
      CONCAT()	        Combines two or more strings into one.                 
      UPPER()  	        Converts characters to uppercase.
      LOWER()        	Converts characters to lowercase.
      LENGTH()	        Returns the length of a string in bytes in MySQL.
      CHAR_LENGTH()  	Returns the number of characters in a string.
      TRIM()	        Removes specified characters, or spaces by default, from the beginning and end of a string.
      LTRIM()        	Removes leading spaces from a string.
      RTRIM()	        Removes trailing spaces from a string.
      SUBSTRING()    	Extracts a specified portion of a string.
      REPLACE()      	Replaces occurrences of a specified substring with another substring.
      LEFT()	        Extracts characters from the beginning of a string.
      RIGHT()        	Extracts characters from the end of a string.
      LOCATE()      	Returns the position of a substring within a string in MySQL.

UPPER | LOWER

       General Syntax                                              Explanation
      
      SELECT string_function(column_name)      SELECT string_function(column_name) AS result_alias: Applies a string function to 
      AS result_alias                          the specified column and assigns an optional alias to the resulting value. 
      FROM table_name;                         FROM table_name: Identifies the table containing the character-based data.

       General Syntax                                              Explanation

      SELECT UPPER/LOWER            SELECT UPPER() / SELECT LOWER(): Applies the selected function to convert the 
                                    specified string or column values to uppercase or lowercase.
      (column_name)	                (column_name): Specifies the string or column whose letters will be converted.
      AS alias_name                 AS alias_name: Assigns a temporary column heading to the function result. AS is optional.          FROM table_name               FROM table_name: Specifies the table containing the column being queried.
      WHERE column_name =           WHERE column_name = 'string_literal':	Filters records based on a specified text value.
      'string_literal';             'string_literal'	A text value enclosed in single quotation marks.
      
TRIM

      General Syntax                                              Explanation

      SELECT                                       Retrieves the specified data or expression.
      TRIM([{BOTH | LEADING | TRAILING}            Function that removes specified characters from the beginning, end, or both
                                                   ends of a string.
                                                   BOTH: Removes characters from both ends of the string. This is the default 
                                                   behavior.
                                                   LEADING:	Removes characters from the beginning of the string.
                                                   TRAILING	Removes characters from the end of the string.
      [removed_character/rmstr]                    [removed_character/rmstr]:	Specifies the character or sequence of characters 
                                                   to remove. If omitted, spaces are removed by default.
      FROM given_string])                          FROM: Separates the character to be removed from the original string.
                                                   given_string:The original string or column containing the text to be trimmed.
      FROM table_name;                             FROM table_name	Optional. Specifies the table containing the column being 
                                                   trimmed.

REPLACE

      General Syntax                                              Explanation

      SELECT                                  Retrieves the specified data or expression.
      REPLACE                                 Function that replaces occurrences of one string with another.
      (str, old_string, new_string)           str: The string or column containing the text to modify.
                                              old_string: The text to be replaced.
                                              new_string: The replacement text.
      FROM table_name;                        Specifies the table from which the data is retrieved.
                                              The name of the table containing the specified column.

CONCAT()

      General Syntax                                              Explanation
      
      SELECT CONCAT                           SELECT CONCAT()	Uses the CONCAT() function to combine two or more strings or
                                              column values into one string.
      (string1, string 2,..)                  Specifies the strings or column values to be combined. Arguments are separated by 
                                              commas.
      FROM table_name                         FROM table_name	Specifies the table containing the columns being combined (when 
                                              using column values).

Numeric/Mathematical Functions: Perform mathematical calculations and operations on numeric values.

      Function	                    Description
      ABS()                	Returns the absolute value of a number.
      ROUND()              	Rounds a numeric value to a specified number of decimal places.
      CEIL() / CEILING()  	Rounds a number upward to the nearest integer.
      FLOOR()              	Rounds a number downward to the nearest integer.
      MOD()	                Returns the remainder of a division operation.
      POWER() / POW()      	Raises a number to a specified power.
      SQRT()	            Returns the square root of a number.
      RAND()	            Generates a pseudorandom number.
      TRUNCATE()          	Truncates a numeric value to a specified number of decimal places in MySQL.
      SIGN()	            Returns the sign of a numeric value.
      EXP()                	Returns the exponential value of a number.
      LOG()                	Calculates a logarithm.

      General Syntax                                              Explanation
       
      SELECT
      numeric_function(column_name)         SELECT numeric_function(column_name) AS result_alias: Applies a mathematical 
      AS result_alias                       function to the specified numeric column and assigns an optional alias to the 
                                            calculated result.
      FROM table_name;                      FROM table_name: Identifies the table containing the numeric data.


      SELECT function_name                  Applies a numerical or mathematical function to a value or column.
      (column_name [,numerical_value])      column_name: Specifies the numerical column on which the function operates.
                                            numerical_value: Supplies an additional number when required by the function, such
                                            as a decimal-place setting or divisor. * the comma belongs to the optional second 
                                            argument.
      AS alias_name                         AS alias_name: Assigns a temporary column heading to the calculated result.
      FROM table_name                       FROM table_name: Specifies the table containing the numerical data.
      WHERE condition;                      WHERE condition: Optional. Filters records before the function is applied.
            
      *Some mathematical functions require multiple arguments, such as ROUND(number, decimal_places) or POWER(base, exponent).

SUM() and AVG() 

      Purpose:
      - SUM() – Calculates the total of numerical values in a column.
      - AVG() – Calculates the average of numerical values in a column.

      General Combined Syntax                                          Explanation
      
      SELECT SUM(column_name) AS alias_name,     SELECT SUM() / AVG()	Calculates the total or average of the specified numerical 
             AVG(column_name) AS alias_name      column.
                                                 column_name	Specifies the numerical column being calculated.
                                                 AS alias_name	Assigns a temporary heading to each calculated result.        
      FROM table_name                            FROM table_name	Specifies the table containing the numerical data.
      WHERE condition;                           WHERE condition	Optional. Filters records before calculating the total or 
                                                 average.
                                                 
MOD() – Modulus Function

      Purpose: Returns the remainder after dividing one numerical value by another.

      Basic Syntax                                                 Explanation
      
      SELECT MOD(dividend, divisor)          SELECT MOD()	Performs a division operation and returns the remainder.
                                             dividend: The numerical value being divided.
                                             divisor	The numerical value used to divide the dividend.
      AS alias_name                          AS alias_name	Assigns a temporary heading to the resulting remainder.
      FROM table_name;                       FROM table_name	Specifies the table containing the numerical values, when using 
                                             columns.

ROUND() and TRUNCATE() 

    These functions control the number of decimal places displayed in a numerical result, but they handle the digits differently.

      Purpose:
      - ROUND() – Rounds a number to the specified number of decimal places.
      - TRUNCATE() – Removes digits beyond the specified decimal position without rounding.

      General Combined Syntax                                      Explanation
      
      SELECT ROUND(column_name, decimal_places)       SELECT ROUND() / TRUNCATE(): Rounds or removes decimal digits from the 
                                                      specified numerical value.
                                                      column_name: Specifies the numerical value or column being modified
                                                      decimal_places: Specifies the number of decimal places to retain.
      AS alias_name,                                  AS alias_name: Assigns a temporary heading to the calculated result.
      TRUNCATE(column_name, decimal_places)           ....
      AS alias_name                                   ....
      FROM table_name;                                FROM table_name: Specifies the table containing the numerical data.
      
          
Date and Time Functions: Retrieve, manipulate, calculate, and format date and time values.

      These functions are commonly used for tracking transactions, calculating durations, managing schedules, analyzing time-
      based records, and formatting dates for reporting.

CURRENT_DATE(), CURRENT_TIME(), CURRENT_TIMESTAMP()

      Purpose:
      - CURRENT_DATE() – Returns the current date.
      - CURRENT_TIME() – Returns the current time.
      - CURRENT_TIMESTAMP() – Returns the current date and time.

      CURRENT_DATE() returns the current date as:    
        'YYYY-MM-DD'
      CURRENT_TIME() returns the current time as:
        'HH:MM:SS' format if used in a string contect.
         HHMMSS format if used in a numeric context.
      CURRENT_TIMESTAMP() will return the current date as:
        'YYYY-MM-DD HH:MM:SS' format if used in a string contect.
         YYYYMMDDHHMMSS format if used in a numeric context.

      General Combined Syntax:                                        Explanation
      
      SELECT CURRENT_DATE() AS Current_Date,            SELECT CURRENT_DATE(): Returns the current date.
      CURRENT_TIME() AS Current_Time,                   CURRENT_TIME():	Returns the current time.
      CURRENT_TIMESTAMP() AS Current_Date_Time;         CURRENT_TIMESTAMP(): Returns the current date and time.

MONTH()

      Purpose: Extracts the month number (1–12) from a date.

      Basic Syntax:                                   Explanation
      
      SELECT MONTH(date_column)       SELECT MONTH(date_column): Extracts the month number from the specified date or date column.
      AS Month_Number                 AS Month_Number: Assigns a temporary heading to the resulting value.
      FROM table_name;                FROM table_name: Specifies the table containing the date column.

DATE_FORMAT()

      Purpose: Formats a date or time value according to a specified format string.

      Specifier      	Description                    Specifier      	   Description
      %Y	        Four-digit year (2026).               %p	             AM or PM.
      %y	        Two-digit year (26).                  %i          	   Minutes (00–59).              
      %M	        Full month name (December).           %h          	   Hour (01–12).
      %b	        Abbreviated month name (Dec).         %H          	   Hour (00–23).
      %m	        Two-digit month (12).                 %W          	   Full weekday name (Wednesday).
      %d	        Two-digit day (30).                   %s	           Seconds (00–59).


      Basic Syntax:                                            Explanation
      
      SELECT DATE_FORMAT                    SELECT DATE_FORMAT: Formats the specified date or time value into the requested 
                                            layout.
      (date_column, 'format_string')        (date_column: Specifies the date or time value being formatted.
                                            'format_string'):	Specifies how the date or time should appear using MySQL format 
                                            specifiers.
      AS alias_name                         AS alias_name: Assigns a temporary heading to the formatted result.
      FROM table_name;                      FROM table_name: Specifies the table containing the date or time column.


      
DATEDIFF()

      Purpose: Calculates the difference between two dates in days.

       Basic Syntax                                             Explanation
       
      SELECT DATEDIFF                  SELECT DATEDIFF()	Calculates the number of days between two dates.
      (end_date, start_date)           end_date	Specifies the first date used in the calculation.
                                       start_date	Specifies the second date used in the calculation.
      AS Date_Difference               AS Date_Difference	Assigns a temporary heading to the calculated result.
      FROM table_name;                 FROM table_name	Specifies the table containing the date columns.
  
      
Advanced Functions

      Perform specialized operations, including conditional logic, data conversion, hashing, and handling NULL values.

      Common Advanced Functions
      Function	            Description
      CAST()	        Converts an expression from one data type to another.
      CONVERT()      	Converts data types or character sets, depending on the DBMS and syntax.
      COALESCE()	    Returns the first non-NULL expression from a list.
      NULLIF()	        Returns NULL when two expressions are equal; otherwise, returns the first expression.
      IFNULL()      	Returns an alternative value when an expression is NULL in MySQL.
      ISNULL()      	Checks for NULL in MySQL; SQL Server uses ISNULL() for NULL replacement.
      IF()          	Returns one of two values based on a condition in MySQL.
      MD5()          	Generates a 128-bit MD5 hash represented as hexadecimal characters.
      SHA2()        	Generates a SHA-2 hash using a specified hash length in MySQL.
      DATABASE()    	Returns the name of the current default database in MySQL.
      USER()	        Returns the current client user and host information in MySQL.
      VERSION()      	Returns the database server version information.

      Basic Syntax                                        Explanation
      
      SELECT advanced_function          SELECT advanced_function(expression) AS result_alias: Applies the specified function to 
      (expression)AS result_alias       an expression and assigns an optional alias to the resulting value.  
      FROM table_name;                  FROM table_name: Identifies the table containing the data being processed

IF()

      Purpose: Evaluates a condition and returns one value if the condition is true and another if it is false.

      Basic Syntax                                              Explanation
      SELECT IF                                      SELECT IF(): Evaluates a condition and returns one of two specified values.
      (condition, value_if_true, value_if_false)     condition:	Specifies the condition being evaluated.
                                                     value_if_true Value: returned when the condition is true.
                                                     value_if_false	Value: returned when the condition is false or NULL.
      AS alias_name                                  AS alias_name:	Assigns a temporary heading to the resulting column.
      FROM table_name;                               FROM table_name: Specifies the table containing the data.

IFNULL()

      Purpose: Returns an alternative value when an expression evaluates to NULL; otherwise, returns the original value.

      Basic Syntax:                                          Explanation
      
      SELECT IFNULL                   SELECT IFNULL: Checks whether an expression is NULL & substitutes it with an alternative 
                                      value when necessary.
      (expression,                    (expression:	Specifies the value or column being checked.
      alternative_value)              alternative_value): Specifies the value returned if the expression is NULL.
      AS alias_name                   AS alias_name	Assigns a temporary heading to the resulting column
      FROM table_name;                FROM table_name	Specifies the table containing the data.


IF() and IS NULL Combined Operators

      The IF() function combined with the IS NULL operator performs conditional logic based on whether a value is NULL.
      It allows a query to return a specified value when data is missing and an alternative value when data exists.

      Basic Syntax                                              Explanation
      
      SELECT IF                         SELECT IF(): Evaluates a condition and returns one of two possible values.      
      (column_name IS NULL,             column_name IS NULL: Checks whether the specified column contains a NULL value.
      value_if_true,                    value_if_true: Value returned when the condition is true (NULL).
      value_if_false)                   value_if_false: Value returned when the condition is false (NOT NULL).
      AS alias_name                     AS alias_name: Assigns a temporary name to the resulting column.
      FROM table_name;                  FROM table_name: Specifies the table containing the data.    


Advanced Functions

      Advanced SQL Functions perform specialized operations that extend beyond basic calculations, string manipulation, and date 
      processing.

      Common Advanced Functions
      Function	                 Description
      CAST()     	Converts an expression from one data type to another.
      CONVERT()	    Converts data types or character sets, depending on the DBMS and syntax.
      COALESCE()	Returns the first non-NULL expression from a list.
      NULLIF()	    Returns NULL when two expressions are equal; otherwise, returns the first expression.
      IFNULL()	    Returns an alternative value when an expression is NULL in MySQL.
      ISNULL()	    Checks for NULL in MySQL; SQL Server uses ISNULL() for NULL replacement.
      IF()	        Returns one of two values based on a condition in MySQL.
      MD5()	        Generates a 128-bit MD5 hash represented as hexadecimal characters.
      SHA2()	    Generates a SHA-2 hash using a specified hash length in MySQL.
      DATABASE()	Returns the name of the current default database in MySQL.
      USER()	    Returns the current client user and host information in MySQL.
      VERSION()	    Returns the database server version information.

      General Syntax                                          Explanation
      SELECT                              SELECT advanced_function(expression) AS result_alias: Applies the specified function  
      advanced_function(expression)       to an expression and assigns an optional alias to the resulting value.
      AS result_alias
      FROM table_name;                    FROM table_name: Identifies the table containing the data being processed
      
COALESCE() Function

      The COALESCE() function evaluates multiple expressions and returns the first non-NULL value. If all expressions contain 
      NULL values, the function returns NULL.

      It is commonly used to handle missing data, replace NULL values with alternatives, and ensure meaningful results in SQL 
      queries.

      Basic Syntax                                        Explanation
      
      SELECT COALESCE                          SELECT COALESCE(expression1, expression2, ..., expressionN): Evaluates 
      (expression1,                            expressions from left to right and returns the first non-NULL value. If 
      expression2, ..., expressionN)           all expressions are NULL, the function returns NULL.  
      AS result_alias                          AS result_alias: Assigns an optional alias to the resulting column.
      FROM table_name;                         FROM table_name: Identifies the table containing the data being evaluated.

IN | NOT IN Operator

      The IN | NOT IN operators are conditional operators used to determine whether a specified value matches or does not match
      any value within a list or subquery.

      IN: Returns rows containing values that match at least one value in the specified set.
      NOT IN: Returns rows containing values that do not match any value in the specified set, provided the comparison evaluates
      to TRUE.

      Basic Syntax                                             Explanation

      SELECT column_name(s)                  SELECT column_name(s): Specifies the columns to retrieve.
      FROM table_name                        FROM table_name: Identifies the table containing the data.
      WHERE column_name                      WHERE column_name: Specifies the column whose values will be evaluated.
      [IN | NOT IN]                          [IN | NOT IN] (value1, value2, ..., valueN): Includes or excludes rows based on 
      (value1, value2, ..., valueN);         whether the column value matches any value in the specified list. 

IN | NOT IN with a Subquery

      Uses a subquery to generate a set of values that the outer query evaluates using either the IN or NOT IN operator. 
      
      IN replaces multiple OR comparisons, while NOT IN replaces multiple AND comparisons using <>.

      Basic Syntax                                      Explanation
      
      SELECT column_name(s)                SELECT column_name(s): Specifies the columns to retrieve from the outer query.   
      FROM table_name                      FROM table_name: Identifies the table being queried.
      WHERE column_name [IN | NOT IN]      WHERE column_name [IN | NOT IN]: Includes or excludes rows based on whether the 
                                           specified column matches values returned by the subquery
      (SELECT column_name                  SELECT column_name: Specifies the column whose values are returned by the subquery.
      FROM another_table                   FROM another_table: Identifies the table used by the subquery.
      WHERE condition);                    WHERE condition: Filters the records returned by the subquery.



MD5() Function

      The MD5() function generates a 128-bit hash value from an input string and returns a 32-character hexadecimal 
      representation.It is commonly used for generating checksums, comparing data, and detecting changes in stored information.

      Note: MD5 is not cryptographically secure and should not be used for password storage or security-sensitive applications.

      Basic Syntax                                    Explanation
      SELECT MD5(string_expression)       SELECT MD5(string_expression): Applies the MD5 hashing algorithm to the specified string expression and 
                                          returns a 32-character hexadecimal hash.
      AS hash_value                       AS hash_value: Assigns an optional alias to the resulting column.
      FROM table_name;                    FROM table_name: Identifies the table containing the data being hashed.
    

CAST() Function

      The CAST() function converts a value or expression from one data type into another specified data type.

      It is commonly used to ensure data type compatibility, perform calculations, compare values, and prepare data for 
      processing or reporting.

      Basic Syntax                                      Explanation
      
      SELECT CAST                       SELECT CAST(expression AS data_type): Converts the specified expression into the 
      (expression AS data_type)         designated data type.  
      AS converted_value                AS converted_value: Assigns an optional alias to the resulting column.
      FROM table_name;                  FROM table_name: Identifies the table containing the data being converted.

      Common MySQL CAST Data Types
      Data Type              	Description
      CHAR	            Converts a value into a character string.
      SIGNED        	Converts a value into a signed integer (positive or negative).
      UNSIGNED      	Converts a value into a nonnegative integer.
      DECIMAL(M,D)  	Converts a value into a decimal number with specified precision and decimal places.
      DATE	            Converts a value into a date.
      DATETIME      	Converts a value into a date and time.
      TIME          	Converts a value into a time.

CAST() AS UNSIGNED: Decimal Numbers

      Simple Explanation
      When converting a decimal number to an UNSIGNED integer, MySQL rounds the number to the nearest whole number.
      Decimal values below .5 round down.
      Decimal values of .5 or greater round up for positive exact numbers.

      Basic Syntax                                          Explanation
      
      SELECT                                SELECT: Retrieves the result.
      CAST(decimal_value AS UNSIGNED)       CAST(decimal_value AS UNSIGNED): Converts the decimal value into an unsigned
                                            integer, rounding it to a whole number.
      AS converted_value;                   AS converted_value: Assigns a name to the resulting column.
     

CAST() AS UNSIGNED: Negative Numbers

      Simple Explanation

      MySQL uses a 64-bit unsigned integer representation. A 64-bit unsigned integer can represent values 
      from: 0 to 18,446,744,073,709,551,615

      When converting a negative integer to UNSIGNED, MySQL interprets it using the unsigned 64-bit range.
      Formula:
        2⁶⁴ + negative_value

      In simple terms, MySQL adds the negative number to 18,446,744,073,709,551,616 (2⁶⁴) to produce its unsigned representation.

      Basic Syntax                                Explanation
      
      SELECT                          SELECT: Retrieves the converted result.
      CAST(-value AS UNSIGNED)        CAST(-value AS UNSIGNED): Converts the negative integer into its unsigned 64-bit 
                                      representation. 
      AS converted_value;             AS converted_value: Assigns an alias to the resulting column.    

CASE Statements

      The CASE expression is a conditional construct used to evaluate multiple conditions and return a corresponding result when
      a condition is satisfied. It works similarly to IF() but supports multiple conditions.

      MySQL supports two forms:
      Simple CASE: Compares an expression against multiple possible values.
      Searched CASE: Evaluates multiple conditions independently.   

      MySQL distinguishes between the CASE expression used in SQL queries and the CASE statement used in stored programs.
      CASE expression: Uses END and returns a value.
      CASE statement: Uses END CASE and executes SQL statements within stored programs.

Simple CASE Expression

      Definition: Evaluates an expression against multiple specified values and returns the result associated with the first
      matching value.

      Basic Syntax                                        Explanation
      
      SELECT CASE                         SELECT CASE: Introduces a conditional expression within a SELECT statement.
      column_name                         column_name: Specifies the column whose value will be evaluated.
        WHEN value1 THEN result1          WHEN value1 THEN result1: Returns the specified result when the column matches the
                                          first value.  
        WHEN value2 THEN result2          WHEN value2 THEN result2: Returns the specified result when the column matches the
                                          second value.
        ...                               ...: Indicates that additional WHEN conditions may be included.
        [ELSE default_result]             [ELSE default_result]: Returns a default result when no values match. If omitted, NULL
                                          is returned.
      END AS alias_name                   END AS alias_name: Ends the CASE expression and assigns a temporary name to the
                                          resulting column.
      FROM table_name;                    FROM table_name: Specifies the table containing the data.
      

Searched CASE Expression

      Evaluates multiple conditions and returns the result associated with the first condition that evaluates to TRUE.

      Basic Syntax                                         Explanation
      SELECT CASE                          SELECT CASE: Introduces a conditional expression within a SELECT statement.
        WHEN condition1 THEN result1       WHEN condition1 THEN result1: Returns the specified result when the first condition
                                           is TRUE.
        WHEN condition2 THEN result2       WHEN condition2 THEN result2: Returns the specified result when the second condition
                                           is TRUE.
        ...                                ...: Indicates that additional conditions may be included.
        [ELSE default_result]              [ELSE default_result]: Returns a default result when no conditions are satisfied. If
                                           omitted, NULL is returned.
      END AS alias_name                    END AS alias_name: Ends the CASE expression and assigns a temporary name to the
                                           resulting column.
      FROM table_name;                     FROM table_name: Specifies the table containing the data.

   
CASE Expression with Aggregate Functions

      Combines conditional logic with aggregate functions to perform calculations based on specified conditions.

      Basic Syntax                                                   Explanation
      SELECT grouping_column,                   SELECT grouping_column: Specifies the column used to identify each group.
      SUM(                                      SUM(): Calculates the total of the values returned by the CASE expression.
       CASE                                     CASE: Introduces conditional logic within the aggregate function.
       WHEN condition1 THEN numeric_value1      WHEN condition1 THEN numeric_value1: Returns the specified numeric value when
                                                the condition is TRUE.
       [ELSE numeric_value2]                    [ELSE numeric_value2]: Returns an alternative numeric value when the condition
                                                is not satisfied.
       END)                                     END: Terminates the CASE expression.
        AS alias_name                           AS alias_name: Assigns a temporary name to the calculated result.
      FROM table_name                           FROM table_name: Specifies the table containing the data.
      GROUP BY grouping_column;                 GROUP BY grouping_column: Groups rows sharing the same specified value.


When a CASE Statement Is Useful

      Why use a longer CASE statement when a shorter CASE expression produces the same result? Suppose you want different 
      conditions to trigger entirely different SQL commands.

      General Syntax                                       Explanation

      CASE                                CASE: Begins the conditional CASE statement.
        WHEN                              WHEN: Introduces a condition to be evaluated.
        column_name = value1              column_name = value1: Compares the specified column's value against the given value 
                                          to determine whether the condition is TRUE.
        THEN                              THEN: Specifies the SQL statement to execute when the preceding condition is TRUE.
         UPDATE table_name1               UPDATE table_name1: Identifies the table containing the records to be modified.
         SET column_name = new_value      SET column_name = new_value: Specifies the column to update and the new value to 
                                          assign.
         WHERE condition1;                WHERE condition1: Identifies which records should be updated.

       WHEN                               WHEN: Introduces a condition to be evaluated.
        column_name = value2              column_name = value2: Compares the specified column's value against the given value 
                                          to determine whether the condition is TRUE.
      THEN                                THEN: Specifies the SQL statement to execute when the preceding condition is TRUE.
        DELETE FROM table_name2           DELETE FROM table_name2: Identifies the table from which records will be deleted.
        WHERE condition2;                 WHERE condition2: Identifies which records should be deleted.
      END CASE;                           END CASE;: Terminates the CASE statement.

            *The structural distinctions between CASE statements and Expressions are ( ; ) and END vs END CASE
                       
                                                Example  
      CASE                                                          CASE
      WHEN Employee_Status = 'Active' THEN                          WHEN Employee_Status = 'Active' THEN
        UPDATE Employees                                                   'Eligible for Bonus'
        SET Bonus = 5000
        WHERE Employee_ID = 101;                                     WHEN Employee_Status = 'Inactive' THEN
                                                                             'Not Eligible for Bonus'
      WHEN Employee_Status = 'Inactive' THEN                         ELSE
        DELETE FROM Employee_Sessions                                        'Unknown Status' 
        WHERE Employee_ID = 101;                                     END                     (END closes the CASE expression.)
      END CASE;                                                                       
                                                                                    OR alternative closing
                                                                                    
                                                                     END                      (END closes the CASE expression.)
                                                                     AS Adjusted_Salary        names the resulting column.
                                                                     FROM Employees
                                                                     WHERE Employee_ID = 101;  ; closes the entire SELECT 
                                                                                                 statement.

JOING TABLES

      A JOIN is a SQL operation used to combine rows from two or more tables based on a related columns (Primary Key | Foreign 
      Key) or specified conditions (Constraints). JOINs allow users to retrieve related information stored across multiple 
      tables without permanently combining those tables. Join operations do not modify the original tables.

Types of JOINs

      1. INNER JOIN. Returns only rows that satisfy the JOIN condition in both tables. Example: Retrieve employees who belong to 
      an existing department.

      2. LEFT JOIN (LEFT OUTER JOIN). Returns all rows from the left table and matching rows from the right table. When no match 
      exists, columns from the right table contain NULL. Example: Retrieve all employees, including those without an assigned 
      department.

      3. RIGHT JOIN (RIGHT OUTER JOIN). Returns all rows from the right table and matching rows from the left table. When no 
      match exists, columns from the left table contain NULL. Example: Retrieve all departments, including departments without 
      employees.

      4. FULL OUTER JOIN. Returns matching and nonmatching rows from both tables. Missing values from either side are 
      represented by NULL.

      5. CROSS JOIN. Returns the Cartesian product of two tables, combining every row from the first table with every row from 
      the second table. Example: Generate every possible combination of employees and available work shifts.

      6. SELF JOIN. Joins a table to itself using different table aliases. Example: Retrieve employees alongside their managers 
      when both are stored in the same table.


      General JOIN Syntax                                               Explanation
      
      SELECT                                                 SELECT table1.column1, table2.column2: Specifies the columns to
      table1.column1, table2.column2                         retrieve from each table. The comma separates the selected columns.
      FROM table1                                            FROM table1: Identifies the first table from which data is 
                                                             retrieved.
      [INNER | LEFT | RIGHT] JOIN table2                     [INNER | LEFT | RIGHT] JOIN table2: Specifies the JOIN type and the 
                                                             second table to combine with the first. The brackets represent 
                                                             alternatives and are not typed literally.
      ON table1.common_column = table2.common_column         ON table1.common_column = table2.common_column: Defines the 
                                                             matching condition between the two tables using the equality
                                                             comparison operator (=).
      [WHERE condition]                                      [WHERE condition]: Optionally filters rows based on specified 
                                                             conditions.
      [GROUP BY column_name]                                 [GROUP BY column_name]: Optionally groups rows with matching values.
      [HAVING condition]                                     [HAVING condition]: Optionally filters grouped results.
      [ORDER BY column_name [ASC | DESC]]                    [ORDER BY column_name [ASC | DESC]]: Optionally sorts results in 
                                                             ascending or descending order.
      [LIMIT number];                                        [LIMIT number]: Optionally restricts the number of rows returned.

Important JOIN Syntax Distinctions

      JOIN Type	               Matching Rows	            Nonmatching Rows
      
      INNER JOIN                 	Both                    tables Excluded
      LEFT JOIN                  	Both                    tables Includes unmatched left-table rows
      RIGHT JOIN                	Both                    tables Includes unmatched right-table rows
      FULL OUTER JOIN            	Both                    tables Includes unmatched rows from both tables
      CROSS JOIN        	  All combinations         	    No matching condition required
      SELF JOIN            	Depends on JOIN type	        Depends on JOIN type

      * Important MySQL Notes:

      JOIN without a modifier commonly represents an INNER JOIN.
      LEFT JOIN and LEFT OUTER JOIN are equivalent.
      RIGHT JOIN and RIGHT OUTER JOIN are equivalent.
      INNER JOIN, LEFT JOIN, and RIGHT JOIN commonly use the ON clause to specify matching conditions.
      MySQL also supports USING (column_name) when the JOIN columns have the same name.
      Multiple JOIN clauses can be included in a single query.

INNER JOIN...ON: Identifies the columns from both tables and specify how to compare them.

      SELECT table1.column1, table2.column2                  SELECT table1.column1, table2.column2: Specifies the columns to 
                                                             retrieve from each table.
      FROM table1                                            FROM table1: Identifies the first table from which data is 
                                                             retrieved.
      INNER JOIN table2                                      INNER JOIN table2: Joins the second table to the first, returning 
                                                             rows that satisfy the join condition.
      ON                                                     ON: Introduces the condition used to match rows between the tables.
      table1.column_name = table2.column_name;               table1.column_name = table2.column_name: Identifies the columns 
                                                             from each table and compares their values.

INNER JOIN.. USING: Specifies a column that exists under the same name in both tables and uses it to match records.

      SELECT table1.column1, table2.column2                  SELECT table1.column1, table2.column2: Specifies the columns to 
                                                             retrieve from each table.
      FROM table1                                            FROM table1: Identifies the first table from which data is   
                                                             retrieved.
      INNER JOIN table2                                      INNER JOIN table2: Joins the second table to the first, returning 
                                                             rows that satisfy the join condition.
      USING (common_column);                                 USING (common_column): Identifies a column that exists in both 
                                                             tables with exactly the same name.

INNER JOIN with GROUP BY Clause: Is commonly used with aggregate functions such as COUNT(), SUM(), AVG(), MIN(), and MAX().
      
      Basic Syntax                                              Explanation
      
      SELECT table1.column1,                               SELECT table1.column1: Specifies the column whose values will 
                                                           identify each group in the results.  
      COUNT(table2.column2)                                COUNT(table2.column2): Counts the non-NULL values in the specified
                                                           column for each group.
      AS total_count                                       AS total_count: Assigns an alias to the calculated result.
      FROM table1                                          FROM table1: Identifies the first table.
      INNER JOIN table2                                    INNER JOIN table2: Combines matching records from the second table.
      ON table1.common_column = table2.common_column       ON table1.common_column = table2.common_column: Specifies the columns 
                                                           and condition used to match records between both tables.
      GROUP BY table1.column1;                             GROUP BY table1.column1: Groups the matching records according to the
                                                           specified column.
                                                           
Alternative INNER JOIN Syntax with USING

      Basic Syntax                                        Explanation
      
      SELECT table1.column1,                SELECT table1.column1: Specifies the column used to identify each group.
      COUNT(table2.column2)                 ....
      AS total_count                        ....
      FROM table1                           ....
      INNER JOIN table2                     INNER JOIN table2: Combines matching records from both tables.
      USING (common_column)                 USING (common_column): Identifies the identically named column in both tables 
                                            whose values MySQL compares to match records.
      GROUP BY table1.column1;              GROUP BY table1.column1: Groups the matching records according to the specified
                                            column.

INNER JOIN with GROUP BY and HAVING Clauses

        
