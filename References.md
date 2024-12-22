# Functions (Scaler-Valued)

# Functions (Table-Valued)

# Procedures

## z.usp_AcquireSemaphore
This procedure acqires a counting semaphore on a specific lock resource.

***@Resource*** *nvarchar(200)*, Name of the semaphore.
***@TotalCount*** *int*, size of the semapore, which must be greater than zero. Default value is 1.
***@LockOwner*** *varchar(32)*, Specifies whether the lock is associated with a **Transaction** or a **Session**. Default is **Transaction**. When set to **Transaction**, the semaphore can only be acquired within a transaction and it will be automatically released when the transactioin is committed or rolled back. When set to **Session**, [***z.usp_ReleaseSemaphore***](#z.usp_ReleaseSemaphore) must be called explicitly to release the locks.

This procedure is used to control the concurrency of a process. For example, if multiple threads are calling a procedure like PROC1, it could lead to perfroamnce issue. By using this procedure, you can limit the number of concurrent executions.

Open a connection and execute following to run PROC1. Assuming this procedure takes a long time to run, open another session and execute the same code, it will also run because the semaphore size allows two sessions to execute simultaneously. However, if a thrid session attemps to execute the same code, it will remain in waitng state until the transactoin in Session 1 or Session 2 is committed.

``` sql
-- Session 1
begin tran
exec z.usp_AcquireSemaphore 'Test1', 2 --  define a semaphore with size = 2
---exec PROC1
```
``` sql
-- Session 2
begin tran
exec z.usp_AcquireSemaphore 'Test1', 2 --  define a semaphore with size = 2
---exec PROC1
```

``` sql
-- Session 3
-- It will wait until the transaction in session 1 or 2 is committed
begin tran
exec z.usp_AcquireSemaphore 'Test1', 2 --  define a semaphore with size = 2
---exec PROC1
```

Call [***z.usp_ReleaseSemaphore***](#z.usp_ReleaseSemaphore) to manually relase an acquired semaphore. In this example, since the owner of the semaphore is Transaction, it will be release automatically when hte transaction is either committed or rolled back.


## z.usp_PrintString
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
![Example Image](./images/references/PrintString.png)

## z.usp_ReleaseSemaphore
This procedure releases a semaphore

***@Resource*** *nvarchar(200)*, Name of the semaphore.
***@LockOwner*** *varchar(32)*, Specifies whether the lock is associated with a **Transaction** or a **Session**. Default is Transaction. 

For more informaiton, please check [***z.usp_AcquireSemaphore***](#z.usp_AcquireSemaphore).

# Partitions

# Sequeces
## z.SeqGeneralID
This is a sequence object with a minimum value of 1 and a maximum value of 268,435,455. The values are cached, meaning that if the system restarts, the sequence will reset to 1.

In Schema z, bigint can be encoded using combinationof the date and a sequence number. The date is represented as a bigint value indicating the number of seconds since January 1, 1900. By multiplying the number of seconds by 268,435,456 and add the sequence number, a unique ID is generated. As long as the total number of IDs generated remains below 268,435,456, duplication iwll not occur.

The function ***z.fn_GenerateZSequenceID*** is designed to generate a unique sequence ID with a given datetime.
The function ***z.fn_GetZSequenceID*** is designed to generate a unique sequece ID with current UTC datetime.
The function ***z.fn_DecodeZSequenceID*** is used to decode a datetime encoded bigint back to datetime and sequence number.
The function ***z.fn_ZSequenceIDToDatetime*** is used to extract datetime from encoded bigint

**Example**
``` sql
declare @Date datetime = getutcdate(), @Seq bigint = next value for z.SeqGeneralID
select @Date OriginalDate, @Seq OriginalSequence, i.ID, d.Date, d.Sequence
from (select z.fn_GenerateZSequenceID(@Date, @Seq) ID) i
	cross apply  z.fn_DecodeZSequenceID(i.ID) d
/*
OriginalDate            OriginalSequence     ID                   Date                    Sequence
----------------------- -------------------- -------------------- ----------------------- --------------------
2024-12-21 23:16:59.803 21                   1058658924011454485  2024-12-21 23:16:59.000 21

(1 row affected)

*/
```

# Tables

# Views