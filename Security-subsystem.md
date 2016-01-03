Security subsystem should be built based on Unix-like systems.
h3. The analogy between Linux system files and tables can be drawn as follows
* /etc/passwd -> users table
* /etc/groups -> group table
* /etc/groups | Group List  -> files_user_rights
1. "public" schema should contains such tables:
* users - The table contains username/password information
* groups - The table contains group name
* 