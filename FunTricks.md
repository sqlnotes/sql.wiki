# Eliminate Your Blockers
Picture this: you're ready to unleash your groundbreaking SQL code, only to find it blocked at every turn. Suddenly, you’re the "hero" of the office, staring intensely at [sys.dm_exec_requests]](https://learn.microsoft.com/en-us/sql/relational-databases/system-dynamic-management-views/sys-dm-exec-sessions-transact-sql), identifying blocking sessions like a detective in a mystery novel, and manually [KILL](https://learn.microsoft.com/en-us/sql/t-sql/language-elements/kill-transact-sql)ing them one by one. You look extremely professional, your keyboard clattering like a hacker in a blockbuster movie.

Finally, drenched in sweat, you emerge victorious. Your code runs! But at what cost?

Well, let’s save you the drama (and the caffeine jitters).

Enter [z.usp_RemoveBLocker](References#zusp_removeblocker) - your personal SQL bodyguard. Think of it as the bouncer for your code: it launches a [service job](./Service%20Jobs.md) that hunts down those pesky blockers and gives them the boot. But it’s a classy bouncer—it knows when to leave. The moment your session goes idle (no queries running), the job automatically removes itself, leaving no trace.

Need to vanquish blockers again? Just summon [z.usp_RemoveBLocker](References#zusp_removeblocker) once more.

Here’s how it works:
``` sql
exec z.usp_RemoveBLocker
/*
your crazy workload
*/
```
No more frantic typing. No more "busy hero" moments. Just you, your SQL, and blockers learning to stay out of your way. Do you like it?

# String Operations

Schema z introduces functions manipulating strings.

[z.fn_SplitString](References#zfn_splitstring) This is an enhanced version of [string_split](https://learn.microsoft.com/en-us/sql/t-sql/functions/string-split-transact-sql). It allows multiple characters in the separator which is only one character supported in [string_split](https://learn.microsoft.com/en-us/sql/t-sql/functions/string-split-transact-sql). Recursive [CTE](https://learn.microsoft.com/en-us/sql/t-sql/queries/with-common-table-expression-transact-sql) is used Internally in this function, if the string contains over 100 separated values, [MaxRecursion](https://learn.microsoft.com/en-us/sql/t-sql/queries/with-common-table-expression-transact-sql) query option must be set to zero.
``` sql
declare @LongString nvarchar(max) = replicate('a^^', 300)
select *
from z.fn_SplitString(@LongString, '^^')
option(MaxRecursion 0)
```
![Example Image fn_SplitString.png](./images/fn_SplitString.png)