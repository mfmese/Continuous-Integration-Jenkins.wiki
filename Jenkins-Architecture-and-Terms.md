* Master
* * Schedule Build jobs.
* * Dispatch builds to the slaves for the actual job execution.
* * Monitor the slaves and record the build results.
* * Execute build jobs directyly.

* Slave
* * Execute build jobs dispatched by the master.

* Job / Projects
* * Both are runnable tasks that are controlled and monitored by Jenkins.

* Slave / Nodes
* * Slaves are computers that are set up to build projects for a master.
* * Jenkins runs a separate program called 'Slave Agent' on slaves.
* * When slaves are registered to a master, a master starts distributing leads to slave.
* * Node is used to refer to all machine that are part of Jenkins grid, slaves and master.

* Executor
** It is a separete stream of builds to be run on a node in parallel
** A node can have one or more executors.

* Build 
** it is a result of one of the projects.

* Plugin
** it is a piece of software that extends the core functionality of the core jenkins server.
