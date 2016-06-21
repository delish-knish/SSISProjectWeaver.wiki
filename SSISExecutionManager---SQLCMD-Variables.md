### $(DeployPackageConfiguration)
Developers can maintain their package metadata (packages, dependencies, etc.) within the SSISExecutionManager Visual Studio SQL Server project by putting DML scripts in the _\SSISExecutionManager\Scripts\Sync Configurations.sql_ script file. If metadata is maintained here it is easy to keep metadata and therefore execution behavior up to date in existing database as well as create new pre-populated databases. This SQLCMD variable tells the deployment process whether or not to execute the script file.
### $(EmailRecipientsDefault)
### $(EmailRecipientsMonitors)
### $(SolutionRootDir)
### $(PopulateReferenceData)
### $(DeployExample)
### $(SSISDB)
### $(SSISServerName)