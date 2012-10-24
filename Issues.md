This is a temporary place to put issues until they can be entered into the github.com issue db for the public Druid.

1. If a Firehose always delivers data without any delay, RealtimeNode process will run out of heap trying to keep up.  It should throttle itself instead of crashing.
2. Field names given to MapBasedInputRow() via a Map are case-sensitive, but the intention is to be case-insensitive.
3. The TwitterSpritzerFirehoseFactory example does not terminate properly after SIGTERM (control-C) because some threads are blocked. 
 