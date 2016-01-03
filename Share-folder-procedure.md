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

2. Select all users, which @user may share files with
```bash
select 
    u.user_name
from 
    "public".files_user_rights fur1
    join "public".users u on u.user_id = fur1.user_id
where 
    fur1.group_id in (
      select fur2.group_id    
      from "public".files_user_rights fur2    
      where fur2.user_id = :userId
    )
```

3. 