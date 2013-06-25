Greetings! We see you’ve taken an interest in Druid. That’s awesome! Hopefully this tutorial will help clarify some core Druid concepts. We will go through one of the Real-time Examples, and issue some basic Druid queries. The data source we’ll be working with is the Bitly USA Government website statistics stream. You can see the stream here: http://developer.usa.gov/1usagov. This is a feed of json data that gets updated whenever anyone clicks abit.ly shortened USA.gov website. If you are ready to explore Druid, brave its challenges, and maybe learn a thing or two, read on!

h2. Setting Up

There are two ways to setup Druid: download a tarball, or build it from source.

h3. Download a Tarball

We've built a tarball that contains everything you'll need. You'll find it "here":http://static.druid.io/data/examples/druid-services-0.4.6.tar.gz.
Download this bad boy to a directory of your choosing.

You can extract the awesomeness within by issuing:
<pre>tar -zxvf druid-services-0.4.6.tar.gz</pre>

Not too lost so far right? That's great! If you cd into the directory:
<pre>cd druid-services-0.4.6-SNAPSHOT</pre>

You should see a bunch of files:
* run_example_server.sh
* run_example_client.sh
* LICENSE, config, examples, lib directories

h3. Clone and Build from Source

The other way to setup Druid is from source via git. To do so, run these commands:

```
git clone git@github.com:metamx/druid.git
cd druid
git checkout druid-0.4.32-branch
./build.sh
```

You should see a bunch of files: 

```
DruidCorporateCLA.pdf	README			common			examples		indexer			pom.xml			server
DruidIndividualCLA.pdf	build.sh		doc			group_by.body		install			publications		services
LICENSE			client			eclipse_formatting.xml	index-common		merger			realtime
```

You can find the example executables in the examples/bin directory:
* run_example_server.sh
* run_example_client.sh

h2. Running Example Scripts

Let's start doing stuff. You can start a Druid [[Realtime]] node by issuing:
<pre>./run_example_server.sh</pre>

Select "webstream". 


Once the node starts up you will see a bunch of logs about setting up properties and connecting to the data source. If everything was successful, you should see messages of the form shown below. If you see crazy exceptions, you probably typed in your login information incorrectly.
<pre><code>
2013-06-25 18:29:41,932 INFO [main] org.mortbay.log - Logging to org.slf4j.impl.Log4jLoggerAdapter(org.mortbay.log) via org.mortbay.log.Slf4jLog
2013-06-25 18:29:42,003 INFO [main] com.metamx.common.lifecycle.Lifecycle$AnnotationBasedHandler - Invoking start method[public void com.metamx.http.client.HttpClient.start()] on object[com.metamx.http.client.HttpClient@7a120cb3].
2013-06-25 18:29:42,006 INFO [main] com.metamx.common.lifecycle.Lifecycle$AnnotationBasedHandler - Invoking start method[public void com.metamx.emitter.core.LoggingEmitter.start()] on object[com.metamx.emitter.core.LoggingEmitter@37d6d61d].
2013-06-25 18:29:42,007 INFO [main] com.metamx.common.lifecycle.Lifecycle$AnnotationBasedHandler - Invoking start method[public void com.metamx.druid.realtime.RealtimeManager.start() throws java.io.IOException] on object[com.metamx.druid.realtime.RealtimeManager@45e33bb8].
</code></pre>

Periodically, you'll also see messages of the form:
<pre><code>
2013-06-25 18:29:43,000 INFO [Thread-5] com.metamx.druid.realtime.firehose.UpdateStream - Successfully added to queue
</code></pre>

These messages indicate you are ingesting events. The Druid real time-node ingests events in an in-memory buffer. Periodically, these events will be persisted to disk. If you are interested in the details of our real-time architecture and why we persist indexes to disk, I suggest you read our "White Paper":http://static.druid.io/docs/druid.pdf.

Okay, things are about to get real (-time). To query the real-time node you've spun up, you can issue:
<pre>./run_example_client.sh</pre>

Select "webstream" once again. This script issues [[GroupByQuery]]s to the twitter data we've been ingesting. The query looks like this:

```json
{
   "queryType":"groupBy",
   "dataSource":"webstream",
   "granularity":"all",
   "dimensions":[
      "geo_region"
   ],
   "orderBy":{
      "type":"default",
      "columns":[
         {
            "dimension":"rows",
            "direction":"DESCENDING"
         }
      ],
      "limit":10
   },
   "aggregations":[
      {
         "type":"count",
         "name":"rows"
      },
      {
         "type":"doubleSum",
         "fieldName":"known_users",
         "name":"known_users"
      }
   ],
   "filter":{
      "type":"selector",
      "dimension":"country",
      "value":"US"
   },
   "intervals":[
      "2012-10-01T00:00/2020-01-01T00"
   ]
}

```

This is a **groupBy** query, which you may be familiar with from SQL. We are grouping, or aggregating, via the **dimensions** field: ["geo_region"]. We are **filtering** via the **"country"** dimension, to only look at website hits in the US. Our **aggregations** are what we are calculating: a row count, and the sum of the number of known users in our data.

The result looks something like this:

```json
[
    {
        "version": "v1",
        "timestamp": "2012-10-01T00:00:00.000Z",
        "event": {
            "utc_offset": "-10800",
            "tweets": 90,
            "lang": "en",
            "rows": 81
        }
    },
    {
        "version": "v1",
        "timestamp": "2012-10-01T00:00:00.000Z",
        "event": {
            "utc_offset": "-14400",
            "tweets": 177,
            "lang": "en",
            "rows": 154
        }
    },
...
```

This groupBy query is a bit complicated and we'll return to it later. For the time being, just make sure you are getting some blocks of data back. If you are having problems, make sure you have "curl":http://curl.haxx.se/ installed. Control+C to break out of the client script.

h2. Querying Druid

In your favorite editor, create the file:
<pre>time_boundary_query.body</pre>

Druid queries are JSON blobs which are relatively painless to create programmatically, but an absolute pain to write by hand. So anyway, we are going to create a Druid query by hand. Add the following to the file you just created:
<pre><code>
{ 
  "queryType"  : "timeBoundary",
  "dataSource" : "webstream"
}
</code></pre>

The [[TimeBoundaryQuery]] is one of the simplest Druid queries. To run the query, you can issue:
<pre><code> curl -X POST 'http://localhost:8080/druid/v2/?pretty' -H 'content-type: application/json'  -d @time_boundary_query.body</code></pre>

We get something like this JSON back:

```json
[
   {
      "timestamp":"2013-06-10T19:09:00.000Z",
      "result":{
         "minTime":"2013-06-10T19:09:00.000Z",
         "maxTime":"2013-06-10T20:50:00.000Z"
      }
   }
]
```
That's the result. What information do you think the result is conveying? 
...
If you said the result is indicating the maximum and minimum timestamps we've seen thus far (summarized to a minutely granularity), you are absolutely correct. I can see you are a person legitimately interested in learning about Druid. Let's explore a bit further.

Return to your favorite editor and create the file:
<pre>timeseries_query.body</pre>

We are going to make a slightly more complicated query, the [[TimeseriesQuery]]. Copy and paste the following into the file:
<pre><code>{
{
   "queryType":"timeseries",
   "dataSource":"webstream",
   "intervals":[
      "2010-01-01/2020-01-01"
   ],
   "granularity":"all",
   "aggregations":[
      {
         "type":"count",
         "name":"rows"
      },
      {
         "type":"doubleSum",
         "fieldName":"known_users",
         "name":"known_users"
      }
   ]
}
</code></pre>

You are probably wondering, what are these [[Granularities]] and [[Aggregations]] things? What the query is doing is aggregating some metrics over some span of time. 
To issue the query and get some results, run the following in your command line:
<pre><code>curl -X POST 'http://localhost:8080/druid/v2/?pretty' -H 'content-type: application/json'  -d @timeseries_query.body</code></pre>

Once again, you should get a JSON blob of text back with your results, that looks something like this:

```json
{
   "result":{
      "known_users":153.0,
      "rows":539
   }
}
```

If you issue the query again, you should notice your results updating.

Right now all the results you are getting back are being aggregated into a single timestamp bucket. What if we wanted to see our aggregations on a per minute basis? What field can we change in the query to accomplish this?

If you loudly exclaimed "we can change granularity to minute", you are absolutely correct again! We can specify different granularities to bucket our results, like so:

```json
{
   "queryType":"timeseries",
   "dataSource":"twitterstream",
   "intervals":[
      "2010-01-01/2020-01-01"
   ],
   "granularity":"minute",
   "aggregations":[
      {
         "type":"count",
         "name":"rows"
      },
      {
         "type":"doubleSum",
         "fieldName":"tweets",
         "name":"tweets"
      }
   ]
}
```

This gives us something like the following:

```json
[
   {
      "timestamp":"2013-06-25T20:27:00.000Z",
      "result":{
         "known_users":33.0,
         "rows":82
      }
   },
   {
      "timestamp":"2013-06-25T20:28:00.000Z",
      "result":{
         "known_users":52.0,
         "rows":137
      }
   },
   {
      "timestamp":"2013-06-25T20:29:00.000Z",
      "result":{
         "known_users":6.0,
         "rows":17
      }
   }
]
```

h2. Solving a Problem

One of Druid's main powers (see what we did there?) is to provide answers to problems, so let's pose a problem. What if we wanted to know what the top states are, ordered by the number of visits by known users, where the country is US, over the last few minutes you've been reading this tutorial? To solve this problem, we have to return to the query we introduced at the very beginning of this tutorial, the [[GroupByQuery]]. It would be nice if we could group by results by dimension value and somehow sort those results... and it turns out we can! 

Let's create the file:
<pre>group_by_query.body</pre>
and put the following in there:
<pre><code>
{
   "queryType":"groupBy",
   "dataSource":"webstream",
   "granularity":"all",
   "dimensions":[
      "geo_region"
   ],
   "orderBy":{
      "type":"default",
      "columns":[
         {
            "dimension":"known_users",
            "direction":"DESCENDING"
         }
      ],
      "limit":10
   },
   "aggregations":[
      {
         "type":"count",
         "name":"rows"
      },
      {
         "type":"doubleSum",
         "fieldName":"known_users",
         "name":"known_users"
      }
   ],
   "filter":{
      "type":"selector",
      "dimension":"country",
      "value":"US"
   },
   "intervals":[
      "2012-10-01T00:00/2020-01-01T00"
   ]
}

</code></pre>

Woah! Our query just got a way more complicated. Now we have these [[Filters]] things and this [[OrderBy]] thing. Fear not, it turns out the new objects we've introduced to our query can help define the format of our results and provide an answer to our question.

If you issue the query:
<pre><code>curl -X POST 'http://localhost:8080/druid/v2/?pretty' -H 'content-type: application/json'  -d @group_by_query.body</code></pre>

You should hopefully see an answer to our question. For my stream, it looks like this:

```json
[
   {
      "version":"v1",
      "timestamp":"2012-10-01T00:00:00.000Z",
      "event":{
         "geo_region":"CA",
         "known_users":7.0,
         "rows":21
      }
   },
   {
      "version":"v1",
      "timestamp":"2012-10-01T00:00:00.000Z",
      "event":{
         "geo_region":"CT",
         "known_users":7.0,
         "rows":9
      }
   },
   {
      "version":"v1",
      "timestamp":"2012-10-01T00:00:00.000Z",
      "event":{
         "geo_region":"WI",
         "known_users":5.0,
         "rows":17
      }
   },
   {
      "version":"v1",
      "timestamp":"2012-10-01T00:00:00.000Z",
      "event":{
         "geo_region":"IL",
         "known_users":5.0,
         "rows":11
      }
   },
   {
      "version":"v1",
      "timestamp":"2012-10-01T00:00:00.000Z",
      "event":{
         "geo_region":"NC",
         "known_users":4.0,
         "rows":7
      }
   },
   {
      "version":"v1",
      "timestamp":"2012-10-01T00:00:00.000Z",
      "event":{
         "geo_region":"VA",
         "known_users":4.0,
         "rows":8
      }
   },
   {
      "version":"v1",
      "timestamp":"2012-10-01T00:00:00.000Z",
      "event":{
         "geo_region":"OH",
         "known_users":4.0,
         "rows":7
      }
   },
   {
      "version":"v1",
      "timestamp":"2012-10-01T00:00:00.000Z",
      "event":{
         "geo_region":"TX",
         "known_users":4.0,
         "rows":10
      }
   },
   {
      "version":"v1",
      "timestamp":"2012-10-01T00:00:00.000Z",
      "event":{
         "geo_region":"MN",
         "known_users":4.0,
         "rows":7
      }
   },
   {
      "version":"v1",
      "timestamp":"2012-10-01T00:00:00.000Z",
      "event":{
         "geo_region":"DC",
         "known_users":3.0,
         "rows":4
      }
   }
]
```

Feel free to tweak other query parameters to answer other questions you may have about the data.

h2. Customize the data!

In the above tutorial, we used a realtime dataset given to us to query data. Now you can plug in your own dataset! You can do so using the following steps:

1. Open examples/webstream/webstream_realtime.spec
2. Under the firehose json header, you will find a "url" field. Place the url of your choice into the field. Note that it must be a feed that provides json data without any required key etc.
3. Write the dimensions of the json data as a list under the "dimensions" json header.
4. If you would like to rename the dimensions so that they are more understandable, write down the renamed dimensions (in the same order as the list you wrote for part 3!) in the "newDimensions" json header. If you don't want to rename the dimensions, just use the same list you used in 3.
5. Place the name of your time dimension in the json header "time". So, for instance, if you chose "t" to be your time dimension's name, place "t" under the json header "timeDimension".
6. Have fun!

h2. Additional Information

This tutorial is merely showcasing a small fraction of what Druid can do. If you are interested in more information about Druid, including setting up a more sophisticated Druid cluster, please read the other links in our wiki.

And thus concludes our journey! Hopefully you learned a thing or two about Druid real-time ingestion, querying Druid, and how Druid can be used to solve problems. If you have additional questions, feel free to post in our "google groups page":http://www.groups.google.com/forum/#!forum/druid-development.