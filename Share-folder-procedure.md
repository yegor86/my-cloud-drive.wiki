1. Select all group's names user belongs to
```bash
select 
    g.group_id,
    fur.group_name
from 
    "public".files_user_rights fur
    join "public".groups g on g.group_id = fur.group_id
where
    user_id = :userId
```
2. 