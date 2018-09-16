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