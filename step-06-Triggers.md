* Open project and click configure option 
* select build triggers tab

## Trigger builds remotely 
* selet Trigger builds remotely checkbox option
* Authentication Token : "TOKEN"
* go to url with browser "http://localhost:8080/job/maven-project/build?token=TOKEN"
* when we look at the build history another build is come in jenkins
## Build after other projects are build
* select Build after other projects are build checkbox option
* if the project names are given with comma then first all given project are build then the current project build.
## Build periodically
* it is a schedule builds
* it is used for very long running build jobs
* intense load and performance tests that take many hours to run.
## Build when a change is pushed to Github
* when project is push to github then this build is triggered and jenkins know that.
## Pool SCM
* it is a cron job scheduling service
* Cron Syntax consist of 5 fields
* * minute(0-59) hour(0-23) day of month(1-31) month (1-12) day of week(0-6)(sunday = 0)
* * * allvalid
* * M-N a range of values
* * A,B,Z enumerates multiple values
* * Example
* * * 0 0 * * * every day at midnight
* * * 0 2-4 * * * 2 am, 3 am, and 4 am every day
* after pool scm settings project has extra item "Git Polling Log"