A number of operational notifications can be configured to run via any scheduler, including SQL Server Agent, that can execute stored procedures. 
## Long Running Package 
This notification will alert a user-configurable email distribution list of any package that is running longer than normal, helping administrators get ahead of issues before it's too late.

stored procedure: `ops.SendAndLogLongRunningETLPackageNotification`  
## Blocking Query
This notification will alert a user-configurable email distribution list of queries being blocked for longer than a user configurable duration.

stored procedure: `ops.SendLongRunningBlockingQueryNotification`  
## SSIS Error
This notification is enabled by default during the execution of all ETL Batch Executions to send notifications of errors as they are encountered but it can also be scheduled to run and report all errors logged to SSSIDB over a user-configurable time interval.

stored procedure: `ops.SendSSISErrorsEmail`  
## ETL Batch Status
This notification provides status information for a specific batch execution, giving administrators and end-users insight into the progress of a batch. A typical use case is an 8am notification providing information about a nightly the status of a nightly job, alerting those interested of any delays.

stored procedure: `ops.SendETLBatchGroupsStatusesNotification`  

