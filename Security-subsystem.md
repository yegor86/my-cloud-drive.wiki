Security subsystem should be built based on Unix-like systems.
#####The analogy between Linux system files and tables can be illustrated as follows
* [/etc/passwd](http://www.cyberciti.biz/faq/understanding-etcpasswd-file-format/)               -> users table
* [/etc/groups](http://www.cyberciti.biz/faq/understanding-etcgroup-file/)               -> group table
* _/etc/groups | Group List_  -> files_user_rights
* _file permissions_          -> files table

#####Representation of security information in Postgres  
1. "public" schema should contain such tables:
  * users - The table contains _username/password_ information
  * groups - The table contains group name
  * files_user_rights
2. "user" schema should contain all other tables such as
  * files
  * etc

#####Application "mydrive" role
1. "mydrive" is granted to perform DB operations for "public" schema.  
2. "mydrive" is granted to perform DB operations for user's schemas
3. "mydrive" role should include "Create DB" postgres attribute.
4. The application uses "mydrive" role to access user's schemas
 
#####User role
1. Every schema has its own role which is NOT granted to READ/WRITE other users' schemas
2. User role along with its DB user account is passed to the corresponding client for accessing his or her DB schema.
3. User role has read only access to "public" schema