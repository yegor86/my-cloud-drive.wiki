Security subsystem should be implemented in the similar way as it done in Unix-like systems.
An analogy between Linux system files and tables can be drawn, namely
* /etc/passwd -> users table
* /etc/groups -> group table
* /etc/groups | Group List  -> files_user_rights
1. "public" schema should contains such tables:
* users - The table contains username/password information
* groups - The table contains group name
* 