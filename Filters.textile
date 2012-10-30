A filter is a JSON object indicating which rows of data should be included in the computation for a query.  It's essentially the equivalent of the WHERE clause in SQL. There are 5 types of filters.

h3. Selector filter

The simplest filter is a selector filter. The selector filter will match a specific dimension with a specific value. selector filters can be used as the base filters for more complex Boolean expressions of filters.

The grammar for a SELECTOR filter is as follows:

<pre><code>
"filter" : {
    "type": "selector",
    "dimension": <dimension_string>
    "value" : <dimension_value_string>
}
</code></pre>

This is the equivalent of @WHERE <dimension_string> = '<dimension_value_string>'@

h3. AND

The grammar for an AND filter is as follows:

<pre><code>
"filter" : {
    "type": "and",
    "fields": [<filter>, <filter>, ...]
}
</code></pre>

The filters in fields can be any other filter defined on this page.

h3. OR

The grammar for an OR filter is as follows:

<pre><code>
"filter" : {
    "type": "or",
    "fields": [<filter>, <filter>, ...]
}
</code></pre>

The filters in fields can be any other filter defined on this page.

h3. NOT

The grammar for a NOT filter is as follows:

<pre><code>
"filter" : {
    "type": "not",
    "field": <filter>
}
</code></pre>

The filter specified at field can be any other filter defined on this page.