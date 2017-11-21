Create a JSON query as a string (useful for debugging, query syntax can be found [here](https://docs.microsoft.com/en-us/rest/api/time-series-insights/time-series-insights-reference-query-syntax))

```cs
var jsonQuery = environment.EventQuery("Test")
    .WithSearch(Search.Span(fromDate, toDate))
    .WithLimit(Limit.Top(1, Sort.Descending(Property.TimeStamp)))
    .Where(Filter.Equal(Property.Custom("id", DataType.String), "C032"))
    .ToString();
```

Query events and get JObject

```cs
var jsonObject = await environment.EventQuery("Test")
    .WithSearch(Search.Span(fromDate, toDate))
    .WithLimit(Limit.Top(1, Sort.Descending(Property.TimeStamp)))
    .Where(Filter.Equal(Property.Custom("id", DataType.String), "C032"))
    .ResultsToJObjectAsync();
```

Query events and get typed result

```cs
var myEvents = await environment.EventQuery("Test")
    .WithSearch(Search.Span(fromDate, toDate))
    .WithLimit(Limit.Top(1, Sort.Descending(Property.TimeStamp)))
    .Where(Filter.Equal(Property.Custom("id", DataType.String), "C032"))
    .ResultsToTypeAsync<MyEvent>();
```

In this instance the type MyEvent looks like:

```cs
    public class MyEvent
    {
        [ChronologicalEventField("data.value")]
        public double Value { get; set; }

        public string id { get; set; }
    }
```

Note: at present matching the property names to the resulting Json is case sensitive, if MyEvent.id was MyEvent.Id it would not automatically match and would need a ChronologicalEventField