# Functions (Scaler-Valued)

# Functions (Table-Valued)

# Procedures

## PrintString
This procedure uses the PRINT command to output a long string. If the string contains multiple lines, it is printed line by line. For lines exceeding 4000 characters, the procedure prints 4000 characters at a time.

**Arguments**

***@str*** *nvarchar(max)*, input string.

**Result set**

None.

**Example**
``` sql
declare @str nvarchar(max) = replicate(cast('abc' as varchar(max)), 6000)
exec z.usp_PrintString @str
```
![Example Image](./images/PrintString.png)


# Sequeces
It calls PRINT command to print a long string. When the string contains multiple lines, string is PRINTed line by line. When the length of a line is over 4000, this procedure print 4000 at a time.k
# Tables

# Partitions
