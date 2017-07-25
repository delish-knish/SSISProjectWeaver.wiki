1. The first thing you'll want to do is clone this repository.
1. Now open the SSISExecutionManager solution (SSISExecutionManager.sln) within a version of Visual Studio that supports SQL Server Database Projects (versions 2012 and higher) and SQL Server Integration Services (versions 2012 and higher). 
1. Once the solution is loaded, build the entire solution using the _Release_ configuration so that the .ispac build output is available for deployment (assuming you want to deploy the example project(s)).
![Build](https://github.com/delish-knish/SSISProjectWeaver/blob/master/Documentation/Screenshots/Getting%20Started/1%20Build%20Release%20Config.png)
1. Initiate a "Publish" of the SSISExecutionManager project by right-clicking on the project in the Solution Explorer and choosing _Publish_.
![Publish](https://github.com/delish-knish/SSISProjectWeaver/blob/master/Documentation/Screenshots/Getting%20Started/2%20Publish.png)
1. When presented with the Publish Database dialog, click the _Load Values_ button. Update the variable values to those that are appropriate for your environment. See the _SQLCMD Variables_ wiki page for full descriptions of the variables.
![Load Values](https://github.com/delish-knish/SSISProjectWeaver/blob/master/Documentation/Screenshots/Getting%20Started/3%20Load%20Values.png)
1. Click the _Edit_ button next to the _Target database connection_ text box and configure the connection string for the target database. If the database does not yet exist you will not be able to test the connection but a the deployment process will create a new database for you. 
![Database Config](https://github.com/delish-knish/SSISProjectWeaver/blob/master/Documentation/Screenshots/Getting%20Started/4%20Database%20Connection%20Config.png)
1. Click the _Publish_ button.
![Publish](https://github.com/delish-knish/SSISProjectWeaver/blob/master/Documentation/Screenshots/Getting%20Started/5%20Publish.png)
1. Once the Publish process is complete there will be a new SSISExecutionManager database, SSISExecutionManagerExample1 SQL Agent job, and ExampleProjectA and ExampleProjectB under the SSISExecutionManager_Example1 folder in the Integration Services Catalog.
1. Attempt to run the SSISExecutionManagerExample1 SQL Agent job. If everything was deployed correctly it should execute successfully in a minute or so. 
1. Explore the data in the SSISExecutionManager database for both configuration data (ctl schema) as well as for execution data (log schema). This will help you familiarize yourself with how to control the execution behavior of SSIS Project Weaver.
1. If you'd like to get a better understanding of how the project works you can walk through the code starting with the ctl.ExecuteETLBatch stored procedure and review the Entry Point wiki page.