1. Visual Studio 2012 or later.
1. SSDT database and SSDT BI plugins for Visual Studio. If installed with SQL Server 2016, everything is included within a single install found under _Installation -> Install SQL Server Data Tools_.
1. SQL Server 2012 Standard, Enterprise, or Developer Edition database engine and SSIS instance to install the SSISExecutionManager database on. 
1. An Integration Services Catalog.
1. Database Mail and Database Mail XPs must be enabled.
1. xp_cmdshell must be enabled.

*The SSISExecutionManager database must reside on the same instance as the SSIS catalog that will contain the projects/packages to be managed.