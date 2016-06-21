### $(DeployPackageConfiguration)
Developers can maintain their package metadata (packages, dependencies, etc.) within the SSISExecutionManager Visual Studio SQL Server project by putting DML scripts in the _\SSISExecutionManager\Scripts\Sync Configurations.sql_ script file. If metadata is maintained here it is easy to keep metadata and therefore execution behavior up to date in existing database as well as create new pre-populated databases. This SQLCMD variable tells the deployment process whether or not to execute the script file.
### $(EmailRecipientsDefault)
A semicolon separated list of email addresses that are sent standard emails such package execution errors.
### $(EmailRecipientsMonitors)
A semicolon separated list of email addresses that at are sent "ops" types of emails such as long running package alerts.
### $(SolutionRootDir)
The root directory of the SSISProjectWeaver solution files. This is used for some deployment activities.
### $(PopulateReferenceData)
A boolean determines whether the ref schema tables are populated and/or updated. 
### $(DeployExample)
A boolean determines whether the Example project is deployed.
### $(SSISDB)
The name of the SSISDB database.
### $(SSISServerName)
The name or IP address of the server that SSIS is running on.