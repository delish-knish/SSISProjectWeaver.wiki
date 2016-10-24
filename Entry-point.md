The entry-point to the SSISExecutionManager process is a stored procedure named **`[ctl].[ExecuteETLBatch]`**. This stored procedure will run until it executes all packages within the batch successfully, encounters an unhandled exception, or is instructed to end by the outcome of a user-defined SQL Command. The stored procedure has three input parameters:

**`@CallingJobName`** VARCHAR(128): This parameter is used to identify unique batch executions in the event that the stored procedure must be restarted and the batch continued. It is required because a single batch definition can be referenced by multiple jobs and the process must ensure that it identifies the correct instance to restart. 

**`@SSISEnvironmentName`** VARCHAR(128): This is the SSISDB catalog environment name to be used to retrieve configuration values for the execution.

**`@ETLBatchId`** INT: This parameter refers to the ID found in the ctl.ETLBatch table which contains Batch definitions. Batch definitions contain phases which contain the ETL packages to be executed. 