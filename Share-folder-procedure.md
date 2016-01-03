1. Select all group's names user belongs to
```bash
select 
    g.group_id,
    fur.group_name
from 
    files_user_rights fur
    join groups g on g.group_id = fur.group_id
where
    user_id = :userId
```
2. 