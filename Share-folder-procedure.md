1. Select all group's names @user belongs to
```bash
select 
    g.group_id,
    fur.group_name
from 
    "public".files_user_rights fur
    join "public".groups g on g.group_id = fur.group_id
where
    fur.user_id = :userId
```
2. Select all users, which @user may share with
```bash
select user_id 
from "public".files_user_rights fur1
where fur1.group_id in (
  select fur2.group_id    
  from "public".files_user_rights fur    
  where fur.user_id = :userId
)
```