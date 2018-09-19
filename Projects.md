# Create New Project
* click new item
* enter a item name "maven-project"
* select freestyle project
* click OK

# Configuration
* General tab
* * Description : "This is our first maven project"
* * Source code Management
* * * repository url : "https://github.com/project/new_project.git"
* * Build
* * *  Chose "invoke top level maven targets"
* * * Maven Version : choose localMaven
* * * Goals: write "clean package"
* Click Save button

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