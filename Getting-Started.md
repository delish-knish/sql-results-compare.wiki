1. The first thing you'll want to do is clone this repository.
1. Now open the SqlResutlsCompare solution (SqlResultsCompare.sln) within a version of Visual Studio that supports SQL Server Database Projects (versions 2012 and higher). 
1. If Nuget packages (log4net and CommandLine) are missing, open the Nuget Package Manager Console (Tools -> Nuget Package Manager -> Package Manager Console) and execute the following: Update-Package -reinstall
1. Build the project with the Release configuration.
1. Review the App.config file and make any necessary changes
1. Run the application with the -i option to deploy the SqlResultsCompare database that contains the objects necessary to execute remote queries and create the comparison output files.
 