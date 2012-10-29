# Examples

There are two easy to run examples of the realtime service that provide a quick demo of Druid based on `RealtimeStandaloneMain` which is designed to run without Zookeeper, `MySQL`, the master node, broker node, and compute nodes. 

First, use `build.sh` to build the project and subprojects.

## Rand Example

This uses `RandomFirehoseFactory` which emits a stream of random numbers (outColumn, a positive double) with timestamps along with an associated token (target).  This provides a timeseries that requires no network access for demonstration, characterization, and testing. The generated tuples can be thought of as asynchronously produced triples (timestamp, outColumn, target) where the timestamp varies depending on speed of processing.

In a terminal window, start the server with:  `cd examples/rand; ./run_server.sh`

In another terminal window:  `cd examples/rand; ./run_client.sh`

The result of the client query is in JSON format.  The client makes a REST request using the program `curl` which is usually installed on Linux, Unix, and OSX by default.

## Twitter Example

This example has `TwitterSpritzerFirehoseFactory` which will sample the Twitter.com tweet stream.  A normal twitter user login is required to run it.  The credentials are saved in the file twitter.properties and this file is removed when the run_server.sh script finishes. If twitter.properties already exists, then run_server.sh will not prompt and will not remove twitter.properties, so you can avoid entering the credentials by copying the twitter.properties to, say, twitter.properties.bak and after run_server.sh finishes (perhaps due via control-C), you can rename twitter.properties.bak to twitter.properties so it can be found next time. 

In a terminal window, start the server with:  `cd examples/twitter; ./run_server.sh`

In another terminal window:  `cd examples/twitter; ./run_client.sh`

The result of the client query is in JSON format.  The client makes a REST request using the program `curl` which is usually installed on Linux, Unix, and OSX by default.
