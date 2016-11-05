### The following are required before the application can be executed:
1) 1. A SQL Server instance where the SqlResultsCompare database can be deployed. This will be the "query broker" instance.
1. 2) The above SQL Server instance will need xp_cmdshell enabled.
1. 3) The user executing the application will need to be able to create Linked Servers on the above instance.
1. 4) bcp must be installed on the same machine that the application is on.