The data store world is vast, confusing and constantly in flux. This page is meant to help potential evaluators decide whether Druid is a good fit for the problem one needs to solve. If anything about it is incorrect please provide that feedback on the mailing list or via some other means, we will fix this page.

###Druid?
* You need to do interactive, fast, exploration of large amounts of data
* You need analytics (not key value store)
* You have a lot of data (10s of Billions of events added per day, 10s of TB of data added per day)
* You want to do your analysis on data as it's happening (realtime)
* Your store needs to be always-on, 24x7x365 and years into the future.

###Not Druid?
* The amount of data you have can easily be handled by MySql
* Your querying for individual entries or doing lookups (Not Analytics)
* Batch is good enough
* Canned queries is good enough
* Downtime is no big deal

###Druid vs...
* [[Druid-vs-Impala-or-Shark]]
* [[Druid-vs-Redshift]]
* [[Druid-vs-Vertica]]
* [[Druid-vs-Cassandra]]
* [[Druid-vs-Hadoop]]