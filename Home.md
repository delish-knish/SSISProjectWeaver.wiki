# Welcome to the SSISProjectWeaver wiki!

SSISProjectWeaver is a metadata-driven platform for the execution of SQL Server SSIS 2012+ projects. It supports cross-project dependencies as well as SQL-based dependencies. It leverages execution data from SSISDB for a lightweight approach to status-driven execution dependencies.

## Highlights
1. 100% T-SQL based
2. Compatible with SSIS 2012 and later versions
3. Inter and intra-project dependency capabilities: Create metadata-based dependencies between packages within the same project as well as in other projects
4. SQL-based dependencies: Create package execution dependencies/triggers based on the result of any SQL statement that returns a bit value
5. Easy to read views: Show real-time package execution status as logged in SSISDB not matter where the package falls in the execution hierarchy (parent or child).
6. Custom SQL commands: Execute custom SQL within a batch/load without having to add or modify SSIS packages
7. Built on top of SSISDB: All execution status-based logic built on top of the out-of-the-box SSISDB database
8. Extensive logging: Logging of batch events including events such as Batch Creation, Batch Completion, Identifying Packages to Execute, Package Execution, Error, Error Notification Sent, SQL Command Executed, etc. Logging of package execution for all packages, not just parent/entry-point packages as most SSISDB reports reflect.