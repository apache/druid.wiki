<!-- The indexing service is an experience that is difficult to characterize with words. The indexing service is philosophical transcendance, an infallible truth that will shape your soul, mold your character, and define your reality. The indexing service is creating world peace, playing with puppies, unwrapping presents on Christmas morning, cradling a loved one, and beating Goro in Mortal Kombat for the first time. The indexing service is sustainable economic growth, global propensity, and a world of transparent financial transactions. The indexing service is a true belieber. The indexing service is panicking because you forgot you signed up for a course and the big exam is in a few minutes, only to wake up and realize it was all a dream. What is the indexing service? More like what isn't the indexing service. The indexing service is here and it is ready, but are you? -->

The indexer or indexing service is a distributed task/job queue. It accepts requests in the form of [[Tasks]] and executes those tasks across a set of worker nodes. Worker capacity can be automatically adjusted based on the number of tasks pending in the system. The indexing service is highly available, has built in retry logic, and can backup per task logs in deep storage.

The indexing service is composed of two main components, a coordinator node that manages task distribution and worker capacity, and worker nodes that execute tasks in separate JVMs.

h2. Indexer Coordinator Node

The indexer coordinator node exposes HTTP endpoints where tasks can be submitted by posting a JSON blob to specific endpoints. It can be started by launching IndexerCoordinatorMain.java. The indexer coordinator node can operate in local mode or remote mode. In local mode, the coordinator and worker run in the same JVM. In remote mode, worker processes exist on external JVMs and tasks are submitted via Zookeeper.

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

The coordinator retrieves worker setup metadata from the Druid MySQL config table. This metadata contains information about the version of workers to create, the maximum and minimum number of workers in the cluster at one time, and additional information required to automatically create workers.

Tasks are submitted to workers until those workers hit capacity. If all workers in a cluster are at capacity, the indexer coordinator node automatically creates new worker resources.

The Autoscaling mechanisms currently in place are tightly coupled with our deployment infrastructure but the framework should be in place for other implementations. We are highly open to new implementations or extensions of the existing mechanisms. In our own deployments, worker nodes are Amazon AWS EC2 nodes and they are provisioned to register themselves in a galaxy environment. 

h4. Configuration

An example config for an indexer coordinator node with annotations about what each config parameters does is provided below:

*Note: Some of these configurations may change in the nearish future. The indexer was formerly called the merger and not all the configs have been adjusted yet.

<pre>
-Ddruid.host=localhost:8087 [Host name]
-Ddruid.port=8087 [Host port]
-Ddruid.service=druid/cluster_type/indexer [Service name]
-Ddruid.zk.service.host=0.0.0.0 [Zookeeper cluster IP(s)]
-Ddruid.zk.paths.base=/druid/indexer/ [Base ZK path]
-Ddruid.zk.paths.discoveryPath=/discovery [Path for Curator discovery]
-Ddruid.zk.paths.indexer.announcementsPath=/druid/indexer/announcements [ZK path where workers announce their online state]
-Ddruid.zk.paths.indexer.leaderLatchPath=/druid/indexer/leaderLatchPath [A single coordinator node is elected as the leader by using this ZK path]
-Ddruid.zk.paths.indexer.statusPath=/druid/indexer/status [ZK path where task statuses are announced]
-Ddruid.zk.paths.indexer.tasksPath=/druid/demo/indexer/tasks [ZK path where task assignments are announced]
-Ddruid.emitter.period=PT60S [How often the emitter emits metrics]
-Dcom.metamx.emitter.http=false [Emitter configuration]
-Dcom.metamx.emitter.http.url=http://<URL>/ [Http endpoint to emit metrics]
-Dcom.metamx.emitter.logging=false [Enable or disable emitter]
-Ddruid.database.connectURI=<URL> [Database connection URL]
-Ddruid.database.user=<USERNAME>
-Ddruid.database.password=<PASSWORD>
-Ddruid.database.segmentTable=sample_segments [Druid segment table name]
-Ddruid.database.poll.duration=PT1M [How often to poll the Druid segment table]
-Ddruid.master.period.segmentMerger=60S [How often to issue merge requests for segments]
-Ddruid.merger.runner=remote [Whether workers are remote or local]
-Ddruid.merger.taskDir=/opt/mnt/persistent/task/ [Only used for local task workers, but is still a required config, this is technically a bug]
-Ddruid.pusher.s3.bucket=some_bucket [If S3 is your deep storage, bucket name goes here]
-Ddruid.pusher.s3.baseKey=foo [If S3 is your deep storage, key name goes here]
-Ddruid.indexer.configTable=sample_config [Druid config table]
-Ddruid.indexer.strategy=ec2 [AutoScaling strategy name]
-Ddruid.indexer.workerSetupConfigName=worker_setup [Config name for worker setup]
-Ddruid.merger.hadoopWorkingPath=/tmp/druid-indexing [Only used for local task workers, but is still a required config, this is technically a bug]
</pre>

h4. Console

The indexer console can be used to view pending tasks, running tasks, available workers, and recent worker creation and termination. The console can be accessed at:
<pre>http://<COORDINATOR_IP>:8080/static/console.html</pre>

h2. Worker Node

The worker node executes submitted tasks. It can be started manually via WorkerNode.java or the indexer coordinator can automatically create workers if it is running in remote mode and autoscaling is enabled.

h4. Configuration

An example config for an worker node with annotations about what each config parameters does is provided below:

*Note: Some of these configurations may change in the nearish future. The indexer was formerly called the merger and not all the configs have been adjusted yet.

<pre>
-Ddruid.host=localhost:8088 [Host name]
-Ddruid.port=8088 [Port number]
-Ddruid.worker.ip=localhost [Worker IP]
-Ddruid.service=druid/sample/scv [Worker service name]
-Ddruid.zk.service.host=0.0.0.0 [Zookeeper cluster IP(s)]
-Ddruid.paths.indexCache=/mnt/persistent/zk_druid/ [Directory where segments will be downloaded]
-Ddruid.zk.paths.base=/druid [Base Zookeeper path]
-Ddruid.zk.paths.discoveryPath=/test/discovery [Curator Service discovery path]
-Ddruid.zk.paths.indexer.announcementsPath=/druid/indexer/announcements [ZK path where workers announce themselves]
-Ddruid.zk.paths.indexer.statusPath=/druid/indexer/status [ZK path where task statuses are announced]
-Ddruid.zk.paths.indexer.tasksPath=/druid/indexer/tasks [ZK path used for task assignment]
-Ddruid.zk.paths.servedSegmentsPath=/druid/servedSegments [ZK path where servers announce the segments they are serving]
-Dcom.metamx.aws.accessKey=accessKey [If you are running Druid on AWS]
-Dcom.metamx.aws.secretKey=secretKey [If you are running Druid on AWS]
-Ddruid.emitter.period=PT60S [How often metrics are emitted]
-Dcom.metamx.emitter.http=false [Whether or not to emit metrics over HTTP]
-Dcom.metamx.emitter.http.url=http://metrics.url.com/ [Http endpoint to emit metrics] 
-Dcom.metamx.emitter.logging=false [Whether or not to log emitter messages]
-Ddruid.database.connectURI=URL [URL of MySQL config database]
-Ddruid.database.user=username [MySQL username]
-Ddruid.database.password=password [MySQL password]
-Ddruid.database.segmentTable=segments [MySQL segment table name]
-Ddruid.database.poll.duration=PT1M [How often to poll the segment table]
-Ddruid.merger.threads=3
-Ddruid.merger.taskDir=/opt/mnt/persistent/task/
-Ddruid.pusher.s3.bucket=metamx-druid-merger
-Ddruid.pusher.s3.baseKey=fjtest
-Ddruid.worker.version=0.0.1
-Ddruid.worker.capacity=1
-Ddruid.merger.hadoopWorkingPath=/tmp/druid-indexing
-Ddruid.worker.masterService=druid:fjy:merger
</pre>