### Requirements (for development)
1. Visual Studio 2012+. We use Visual Studio 2015 Community Edition.
1. SSDT database and SSDT BI plugins for Visual Studio. If installed with SQL Server 2016, everything is included within a single install found under _Installation -> Install SQL Server Data Tools_.

### Requirements (for manual deployment)
1. The requirements for manual deployment are the same as those for development except that there must be a SQL Server 2012 Standard, Enterprise, or Developer Edition database engine and SSIS instance to install the SSISExecutionManager database on. 

*The SSISExecutionManager database must reside on the same instance as the SSIS catalog that will contain the projects/packages to be managed.