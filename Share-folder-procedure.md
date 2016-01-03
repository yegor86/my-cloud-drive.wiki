1. Select all groups user belongs to
```bash
select group_id from files_user_rights where user_id = :userId
```