# For Java Code Quality Plugins
* CheckStle
* PMD
* FindBugs
# For .Net  Code Quality Plugins
* Sonar

# CheckStyle
* It is a code static analysis tool for coding standards 
* * Avoiding multiple blank lines
* * Removing unused variables
* * Enforcing correct indentations
* install Checkstyle plugin from Available Plugins
* After installation is complete go to project configuration
* * add "checkstyle:checkstyle" into Build Goals
* * click Add post-build action DDL andn select public Checkstyle analysis results option
* * click save button
* When build the project
* * New build option is processing
* * When clisk build option after complete, New item "CheckStyle Warnings" visible on the menu
* * click Checkstyle warnings link
* * * it shows warnings and fixed warning details.
* * * by fixing detailed analysis and git commit again. Build run automatically and checkstyle works automatically. 
* * * It shows the fixed status and show graphic about the past
