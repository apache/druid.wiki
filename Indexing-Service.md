<!-- The indexing service is an experience that is difficult to characterize with words. The indexing service is philosophical transcendance, an infallible truth that will shape your soul, mold your character, and define your reality. The indexing service is creating world peace, playing with puppies, unwrapping presents on Christmas morning, cradling a loved one, and beating Goro in Mortal Kombat for the first time. The indexing service is sustainable economic growth, global propensity, and a world of transparent financial transactions. The indexing service is a true belieber. The indexing service is panicking because you forgot you signed up for a course and the big exam is in a few minutes, only to wake up and realize it was all a dream. What is the indexing service? More like what isn't the indexing service. The indexing service is here and it is ready, but are you? -->

The indexing service is a distributed task/job queue. It accepts requests in the form of [[Tasks]] and executes those tasks across a set of worker nodes. Worker capacity can be automatically adjusted based on the number of tasks pending in the system. The indexing service is highly available, has built in retry logic, and can backup per task logs in deep storage.

The indexing service is composed of two main components, a coordinator node that manages task distribution and worker capacity, and worker nodes that execute tasks in separate JVMs.

h2. Indexer Coordinator Node

The indexer coordinator node exposes HTTP endpoints where tasks can be submitted by posting a JSON blob to specific endpoints. It can be started by launching IndexerCoordinatorMain.java. The indexer coordinator node can operate in local mode or remote mode. In local mode, the coordinator and worker run in the same JVM. In remote mode, worker processes exist on external JVMs and tasks are submitted via Zookeeper.

Tasks can be submitted via POST requests to:

bc. http://<COORDINATOR_IP>:<port>/mmx/merger/v1/task

Tasks can cancelled via POST requests to:

bc. http://<COORDINATOR_IP>:<port>/mmx/merger/v1/task/{taskId}/shutdown

Issuing the cancel request once sends a graceful shutdown request. Issuing the cancel request twice in succession will kill -9 the task.

Task status can be retrieved via GET requests to:

bc. http://<COORDINATOR_IP>:<port>/mmx/merger/v1/task/{taskId}/status

Task segments can be retrieved via GET requests to:

bc. http://<COORDINATOR_IP>:<port>/mmx/merger/v1/task/{taskId}/segments

When a task is submitted, the coordinator creates a lock over the data source and interval of the task. The coordinator also stores the task is a MySQL database. The database is read at startup time to bootstrap any tasks that may have been submitted to the coordinator but may not yet have been executed.

The coordinator also exposes a simple UI to show what tasks are currently running on what nodes at

bc. http://<COORDINATOR_IP>:<port>/static

h4. Task Execution

The coordinator retrieves worker setup metadata from the Druid [[MySQL]] config table. This metadata contains information about the version of workers to create, the maximum and minimum number of workers in the cluster at one time, and additional information required to automatically create workers.

Tasks are assigned to workers by creating entries under specific /tasks paths associated with a worker, similar to how the Druid master node assigns segments to compute nodes. See "Worker Configuration":Indexing-Service#configuration-1. Once a worker picks up a task, it deletes the task entry and announces a task status under a /status path associated with the worker. Tasks are submitted to workers until those workers hit capacity. If all workers in a cluster are at capacity, the indexer coordinator node automatically creates new worker resources.

The Autoscaling mechanisms currently in place are tightly coupled with our deployment infrastructure but the framework should be in place for other implementations. We are highly open to new implementations or extensions of the existing mechanisms. In our own deployments, worker nodes are Amazon AWS EC2 nodes and they are provisioned to register themselves in a "galaxy":https://github.com/ning/galaxy environment. 

h4. Configuration

An example config for an indexer coordinator node with annotations about what each config parameters does is provided below:

*Note: Some of these configurations may change in the nearish future. The indexer was formerly called the merger and not all the configs have been adjusted yet.

<pre>
-Ddruid.host=localhost:8087
-Ddruid.port=8087
-Ddruid.service=druid/cluster_type/indexer

-Ddruid.zk.service.host=0.0.0.0
-Ddruid.zk.paths.base=/druid/indexer
-Ddruid.zk.paths.discoveryPath=/discovery
-Ddruid.zk.paths.indexer.announcementsPath=/druid/indexer/announcements
-Ddruid.zk.paths.indexer.leaderLatchPath=/druid/indexer/leaderLatchPath
-Ddruid.zk.paths.indexer.statusPath=/druid/indexer/status
-Ddruid.zk.paths.indexer.tasksPath=/druid/demo/indexer/tasks

-Ddruid.emitter.period=PT60S
-Dcom.metamx.emitter.http=false
-Dcom.metamx.emitter.http.url=http://metrics.url.com/
-Dcom.metamx.emitter.logging=false
-Ddruid.emitter.timeOut=PT300S

-Ddruid.database.connectURI=<URL>
-Ddruid.database.user=<USERNAME>
-Ddruid.database.password=<PASSWORD>
-Ddruid.database.segmentTable=sample_segments
-Ddruid.database.poll.duration=PT1M

-Ddruid.merger.runner=remote
-Ddruid.merger.taskDir=/opt/mnt/persistent/task/
-Ddruid.pusher.s3.bucket=some_bucket
-Ddruid.pusher.s3.baseKey=some_key
-Ddruid.indexer.configTable=sample_config
-Ddruid.indexer.strategy=ec2
-Ddruid.indexer.workerSetupConfigName=worker_setup
-Ddruid.merger.hadoopWorkingPath=/tmp/druid-indexing

-Ddruid.merger.logs.s3bucket=some_bucket
-Ddruid.merger.logs.s3prefix=some_prefix
</pre>

|_. Property |_. Description |_. Default |
| @com.metamx.aws.accessKey@ | The access key to use to access S3. | none |
| @com.metamx.aws.secretKey@ | The secret key to use to access S3. | none |
| @druid.pusher.s3.bucket@ | The bucket to store segments, this is used by Realtime and the Indexing service. | none |
| @druid.pusher.s3.baseKey@ | The base key to use when storing segments, this is used by Realtime and the Indexing service | none |

h4. Console

The indexer console can be used to view pending tasks, running tasks, available workers, and recent worker creation and termination. The console can be accessed at:
<pre>http://<COORDINATOR_IP>:8080/static/console.html</pre>

h2. Worker Node

The worker node executes submitted tasks. It can be started manually via WorkerNode.java or the indexer coordinator can automatically create workers if it is running in remote mode and autoscaling is enabled.

h4. Configuration

An example config for an worker node with annotations about what each config parameters does is provided below:

*Note: Some of these configurations may change in the nearish future. The indexer was formerly called the merger and not all the configs have been adjusted yet.

<pre>
-Ddruid.host=localhost:8088
-Ddruid.port=8088
-Ddruid.worker.ip=localhost
-Ddruid.service=druid/sample/scv

-Ddruid.zk.service.host=0.0.0.0
-Ddruid.paths.indexCache=/mnt/persistent/zk_druid/
-Ddruid.zk.paths.base=/druid
-Ddruid.zk.paths.discoveryPath=/test/discovery
-Ddruid.zk.paths.indexer.announcementsPath=/druid/indexer/announcements
-Ddruid.zk.paths.indexer.statusPath=/druid/indexer/status
-Ddruid.zk.paths.indexer.tasksPath=/druid/indexer/tasks
-Ddruid.zk.paths.servedSegmentsPath=/druid/servedSegments

-Dcom.metamx.aws.accessKey=accessKey
-Dcom.metamx.aws.secretKey=secretKey

-Ddruid.emitter.period=PT60S
-Dcom.metamx.emitter.http=false
-Dcom.metamx.emitter.http.url=http://metrics.url.com/
-Dcom.metamx.emitter.logging=false
-Ddruid.emitter.timeOut=PT300S

-Ddruid.database.connectURI=<URL>
-Ddruid.database.user=username
-Ddruid.database.password=password
-Ddruid.database.segmentTable=segments
-Ddruid.database.poll.duration=PT1M

-Ddruid.merger.threads=3
-Ddruid.merger.taskDir=/mnt/persistent/task/
-Ddruid.merger.hadoopWorkingPath=/tmp/druid-indexing
-Ddruid.pusher.s3.bucket=bucket
-Ddruid.pusher.s3.baseKey=baseKey

-Ddruid.worker.version=0
-Ddruid.worker.capacity=3

-Ddruid.worker.masterService=druid:sample_cluster:indexer

-Ddruid.indexer.fork.hostpattern=localhost:%d
-Ddruid.indexer.fork.startport=8088
</pre>