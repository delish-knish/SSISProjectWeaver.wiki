# Welcome to the SSISProjectWeaver wiki!

SSISProjectWeaver is a metadata-driven platform for the execution of SQL Server SSIS 2012+ projects. It supports cross-project dependencies as well as SQL-based dependencies. It leverages execution data from SSISDB for a lightweight approach to status-driven execution dependencies.

## Highlights
1. 100% T-SQL based
2. Compatible with SSIS 2012+
3. Inter and intra-package dependency capabilities: Create metadata-based dependencies between packages within the same project as well as in other projects
4. SQL-based dependencies: Create package execution dependencies/triggers based on the result of any SQL statement that returns a bit value
6. Execute custom SQL commands within a batch/load without having to add or modify SSIS packages.