# Setup #

Before we start querying druid, we're going to finish setting up a complete cluster on localhost. In [[Loading Your Data]] we setup a [[Realtime]], [[Compute]] and [[Master]] node. If you've already completed that tutorial, skip ahead to 'Booting a Broker Node'.

## Booting a Broker Node ##

Setup a config file at config/broker/runtime.properties that looks like this: 

## Booting a Master Node ##

Setup a config file at config/master/runtime.properties that looks like this: 

## Booting a Realtime Node ##

Setup a config file at config/realtime/runtime.properties that looks like this: 

## Booting a Compute Node ##

Setup a config file at config/compute/runtime.properties that looks like this: 

# Querying Our Data #

Now that we have a complete cluster setup on localhost, its time to query our data!

## Querying Different Nodes ##

As a shared-nothing system, there are three ways to query druid, against the [[Realtime]], [[Compute]] or [[Broker]] node. Querying a Realtime node returns only realtime data, querying a compute node returns only historical segments. Querying the broker will query both realtime and compute segments and compose an overall result for the query. This is the normal mode of operation for queries in druid.

### Querying the Realtime Node ###

### Querying the Compute Node ###

### Querying both Nodes via the Broker ###

* Include realtime.spec/druid indexer json and match it up to queries, outlining similarities and links.