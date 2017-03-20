## Add or Update an ETL Package Configuration
For an SSIS package to be executed by the SSISExecutionManager framework, as part of a batch, at a minimum the package needs to be added to the database and to an ETL Package Group. If necessary, it can also have dependencies defined.

### Add or Update SSIS Package
To add or update an SSIS package that is to execute as part of an ETL Batch use the cfg.SaveETLPackage stored procedure. Using the stored procedure ensures all configuration rules are adhered to.

    EXEC	[SSISExecutionManager].[cfg].[SaveETLPackage]
                @SSISDBPackageName = N'MyPackage.dtsx', --The package to be added/updated. Be sure to include the .dtsx extension.
                @SSISDBProjectName = N'MyIntegrationProject', 
                @SSISDBFolderName = N'MySSISDBFolder', --Typically "PURE EDW"
                @Comments = N'Anything of interest that an admin might want to know.',
                @EntryPointSSISDBPackageName = N'MyParentPackage.dtsx', --If this child is called by a parent package enter the package name. Otherwise, NULL.
                @EnabledInd = 1, --Should this package be executed or ingored.
                @ReadyForExecutionInd = 1, 
                @BypassEntryPointInd = 0, --This is a child package but needs to be executed directly. This is on a case by case basis and should not be defaulted to true.
                @IgnoreDependenciesInd = 0, --Execute the package regardless of the state of its dependencies. This is on a case by case basis and should not be defaulted to true.
                @MaximumRetryAttempts = 5, --If the package might fail due to intermittent issues such as network connectivity, setting retry attempts will enable it to be retried upon failure.
                @OverrideSSISDBLoggingLevelId = NULL, --0=None 1=Basic 2=Performance 3=Verbose 4=Runtime lineage 100=Custom logging level. Setting = 0 can affect the framework since its behavior is controlled by the log data
                @ExecuteSundayInd = 1,
                @ExecuteMondayInd = 1,
                @ExecuteTuesdayInd = 1,
                @ExecuteWednesdayInd = 1,
                @ExecuteThursdayInd = 1,
                @ExecuteFridayInd = 1,
                @ExecuteSaturdayInd = 1,
                @Use32BitDtExecInd = 0, --Requires the 32-bit dtexec
                @SupportSeverityLevelId = 1

### Add or Update ETL Package Group/ETL Package Relationship
For a package to be executed as part of a batch, it must belong to a Package Group.

    EXEC	[SSISExecutionManager].[cfg].[SaveETLPackageGroup_ETLPackage]
                @ETLPackageGroupId = 1, --PK of the group to add the package to. A package must belong to a group if it's going to be executed by a batch.
                @ETLPackageId = 123, --PK of the package 
                @EnabledInd = 1, --True if it is to be executed. False if it is to be ignored.
                @IgnoreForBatchCompleteInd = 0 --True if the owning batch should be considered complete regardless of the outcome of the package execution. Otherwise False.

### Add or Update ETL Package Dependency
Packages can be configured to be dependent on the successful execution of another package.

    EXEC	[SSISExecutionManager].[cfg].[SaveETLPackage_ETLPackageDependency]
               @ETLPackageId = 200, --The package that is dependent on another package.
               @DependedOnETLPackageId = 100, --The package that is depended on.
               @EnabledInd = 1 --If the package dependency should be considered.