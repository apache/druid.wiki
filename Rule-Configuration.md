Note: It is recommended that the master console is used to configure rules. However, the master node does have HTTP endpoints to programmatically configure rules.

h1. Load Rules

Load rules indicate how many replicants of a segment should exist in a server tier.

h2. Interval Load Rule

Interval load rules are of the form: 

<pre>
<code>
{
  "type" : "loadByInterval",
  "interval" : "2012-01-01/2013-01-01",
  "tier" : "hot"
}
</code>
</pre>

type - this should always be "loadByInterval"
interval - A JSON Object representing ISO-8601 Intervals
tier - the configured compute node tier

h2. Period Load Rule

Period load rules are of the form: 

<pre>
<code>
{
  "type" : "loadByInterval",
  "period" : "P1M",
  "tier" : "hot"
}
</code>
</pre>

type - this should always be "loadByPeriod"
period - A JSON Object representing ISO-8601 Periods
tier - the configured compute node tier

The interval of a segment will be compared against the specified period. The rule matches if the period overlaps the interval.

h1. Drop Rules

Drop rules indicate when segments should be dropped from the cluster.

h2. Interval Drop Rule

Interval load rules are of the form: 

<pre>
<code>
{
  "type" : "dropByInterval",
  "interval" : "2012-01-01/2013-01-01",
}
</code>
</pre>

type - this should always be "dropByInterval"
interval - A JSON Object representing ISO-8601 Periods

A segment is dropped if the interval contains the interval of the segment.

h2. Period Drop Rule

Period drop rules are of the form: 

<pre>
<code>
{
  "type" : "dropByPeriod",
  "period" : "P1M"
}
</code>
</pre>

type - this should always be "drp[ByPeriod"
period - A JSON Object representing ISO-8601 Periods

The interval of a segment will be compared against the specified period. The rule matches if the period contains the interval.