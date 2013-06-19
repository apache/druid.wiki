# Setup #

Before we start querying druid, we're going to finish setting up a complete cluster on localhost. In [[Loading Your Data]] we setup a [[Realtime]], [[Compute]] and [[Master]] node. If you've already completed that tutorial, skip ahead to 'Booting a Broker Node'.

## Booting a Broker Node ##

## Booting a Master Node ##

## Booting a Realtime Node ##

## Booting a Compute Node ##

# Querying Our Data #

## Querying Different Nodes ##

As a shared-nothing system, there are three ways to query druid, against the [[Realtime]], [[Compute]] or [[Broker]] node.

### Querying the Realtime Node ###

### Querying the Compute Node ###

### Querying both Nodes via the Broker ###

* Include realtime.spec/druid indexer json and match it up to queries, outlining similarities and links.