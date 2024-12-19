Welcome to the **Schema Z**, a collection of SQL Server scripts and utilities. This library is not designed to solve every challenge you may encounter, but it aims to simplify specific scenarios, such as automated partition management, ETL processes, and many others. 

This is an on-going project, and we are committed to enhancing its functionality and expanding coverage to address more common use cases for both developers and DBAs.

We welcome contributions from the community! Whether you're adding new utilities, enhancing existing ones, or reporting issues, your import is invaluebble and greatly appreciated. Together, we can make **Schema Z** more useful for everyone.

# Install Schema z
Schema z can be installed using the PowerShell script in this repository. Please note that it only supports **PowerShell Core Edition** which can be downloaded from: https://github.com/PowerShell/PowerShell

The installation program deploys code to the database specified in the parameter. If the database does not exist, a new one with specified name will be created.

**Installation Command**

Use install.ps1 with SQL Authentication  to install Schema z:

``` ps
install.ps1 SQLServerName DatabaseName UserName Password
```

Use install.ps1 with Windows Authentication  to install Schema z:
``` ps
install.ps1 myServer MyDatabase
```
**Option parameter**

* -PerformTest

Add -PerformTest parameter to run test after installation.

``` ps
install.ps1 myServer MyDatabase -PerformTest
```

# Uninstall Schema z
A SQL procedure can be called to uninstall Schema z.

``` sql
exec z.usp_RemoveSchemaZ @Confirm = 1
```

# Installation Framework
Unlike other SQL Server deployment tools, the deployment Powershell script for Schema z iterates all the sql files under different sub-folders.