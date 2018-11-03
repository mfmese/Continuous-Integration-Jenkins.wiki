# Create New Job
* Click on the create New Jobs link
* Enter an item name "first-jenkins-job"
* select freestyle project then click ok
* Up comming page there are several tabs 
* * General 
* * * write description area "this is first jenkins job"
* * *  discard old builds ( builds option can consume a lot of disk space). Therefore, this option limits the number of build history.
* * * Disable this project : temprorarly suspend a build during maintanence work, major refactoring.
* * Source Code Management
* * * Jenkins support svn and cvs and code sources can be built by job. just select none.
* * Build Trigger
* * *  if no trigger selected it default selected manually. none of them selected.
* * * click add build steps and select execute shell. and command line write (echo "hello jenkins")
* * click save button

new Job is created on the main menu

# Check and Build Job
* On the main menu job is listed
* **Status ** is green job is build successfully, if it is red, job is buid failed
* **Weather** is sun job is build successfully, if it is cloud, job is build failed
* **Name** name of the job
* **Last Success** has time in second, it is successfully in time, if it is NA then build is failed
* **Last Failure** has NA, it is successfully, if it has time, build is failed
* **Build icon** by click, build starts