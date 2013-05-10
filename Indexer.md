The indexing service is an experience that is difficult to characterize with words. The indexing service is philosophical transcendance, an infallible truth that will shape your soul, mold your character, and define your reality. The indexing service is world peace, puppies, Christmas morning, cradling a loved one, and the feeling of beating Goro in Mortal Kombat for the first time. The indexing service is sustainable economic growth, global propensity, and a world of transparent financial transactions. The indexing service is a true belieber. The indexing service is like the feeling of relief from the time you realized you were unprepared for the big exam for that course you forgot about signing up for, only to wake up and realize it was all a dream. What is the indexing service? More like what isn't the indexing service. The indexing service is here and it is ready, but are you?


The indexing service is a distributed task/job queue. The indexing service accepts requests in the form of [[Tasks]] and executes those tasks across a set of worker nodes. Worker capacity can be automatically adjusted based on the number of tasks pending in the system. The indexing service is highly available, has built in retry logic, and can backup per task logs in deep storage.

The indexing service is composed of two main components, a coordinator node that manages task distribution and worker capacity, and worker nodes that execute tasks in separate JVMs.

h2. Indexer Coordinator Node

The indexer coordinator node exposes HTTP endpoints where tasks can be submitted by posting a JSON blob to specific endpoints.

Tasks can be submitted via POST requests to:
<pre>http://<COORDINATOR_IP>:8080/mmx/merger/v1/task</pre>

Tasks can cancelled via POST requests to:
<pre>http://<COORDINATOR_IP>:8080/mmx/merger/v1/task/{taskId}/shutdown</pre>
Issuing the cancel request once sends a graceful shutdown request. Issuing the cancel request twice in succession will kill -9 the task.

Task status can be retrieved via GET requests to:
<pre>http://<COORDINATOR_IP>:8080/mmx/merger/v1/task/{taskId}/status</pre>

Task segments can be retrieved via GET requests to:
<pre>http://<COORDINATOR_IP>:8080/mmx/merger/v1/task/{taskId}/segments</pre>

When a task is submitted, the coordinator creates a lock over the data source and interval of the task. The coordinator also stores the task is a MySQL database. The database is read at startup time to bootstrap any tasks that may have been submitted to the coordinator but may not yet have been executed.

h4. Task Execution

The coordinator retrieves worker setup metadata from the Druid MySQL config table. This metadata contains information about the version of workers to create, the maximum and minimum number of workers in the cluster, and additional information required to automatically create workers.

Tasks are submitted to workers until those workers hit capacity. If all workers in a cluster are at capacity, the indexer coordinator node automatically creates new worker resources. Currently, there are strategies to automatically provision EC2 nodes and assign them with galaxy configurations. 

h4. Configuration

An example config for an indexing service with annotations about what the config parameters do is provided below:

<pre>
-Ddruid.host=localhost:8087
-Ddruid.port=8087
-Ddruid.service=druid/cluster_type/indexer
-Ddruid.zk.service.host=<ZKIPs
-Ddruid.paths.indexCache=/opt/mnt/persistent/zk_druid/
-Ddruid.zk.paths.announcementsPath=/fjdev/druid/announcements
-Ddruid.zk.paths.discoveryPath=/test/discovery
-Ddruid.zk.paths.indexer.announcementsPath=/fjdev/druid/indexer/announcements
-Ddruid.zk.paths.indexer.leaderLatchPath=/fjdev/druid/indexer/leaderLatchPath
-Ddruid.zk.paths.indexer.statusPath=/fjdev/druid/indexer/status
-Ddruid.zk.paths.indexer.tasksPath=/fjdev/druid/indexer/tasks
-Ddruid.zk.paths.servedSegmentsPath=/fjdev/druid/servedSegments
-Dcom.metamx.aws.accessKey=A
-Dcom.metamx.aws.secretKey=B
-Ddruid.emitter.period=PT600000S
-Dcom.metamx.emitter.http=false
-Dcom.metamx.emitter.http.url=http://in.metamx.com/
-Dcom.metamx.emitter.logging=false
-Ddruid.database.connectURI=xxxx
-Ddruid.database.user=metamx
-Ddruid.database.password=xxxxx
-Ddruid.database.segmentTable=xxx
-Ddruid.database.poll.duration=PT1M
-Ddruid.master.period.segmentMerger=60S
-Ddruid.merger.runner=remote
-Ddruid.merger.taskDir=/opt/mnt/persistent/task/
-Ddruid.pusher.s3.bucket=metamx-druid-merger
-Ddruid.pusher.s3.baseKey=fjtest
-Ddruid.indexer.configTable=fjdev_config
-Ddruid.indexer.strategy=noop
-Ddruid.indexer.workerSetupConfigName=worker_setup
-Ddruid.merger.hadoopWorkingPath=/tmp/druid-indexing
</pre>


h4. Console

The indexer console can be used to view pending tasks, running tasks, available workers, and recent worker creation and termination. The console can be accessed at:
<pre>http://<COORDINATOR_IP>:8080/static/console.html</pre>