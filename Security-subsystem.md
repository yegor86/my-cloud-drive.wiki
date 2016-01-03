Security subsystem should be built based on Unix-like systems.
#####The analogy between Linux system files and tables can be drawn as follows
* _/etc/passwd_               -> users table
* _/etc/groups_               -> group table
* _/etc/groups | Group List_  -> files_user_rights
* _file permissions_          -> files table

#####Representation of security information in Postgres  
1. "public" schema should contains such tables:
  * users - The table contains _username/password_ information
  * groups - The table contains group name
  * files_user_rights

