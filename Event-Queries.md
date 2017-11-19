Create a JSON query as a string (useful for debugging, query syntax can be found [here](https://docs.microsoft.com/en-us/rest/api/time-series-insights/time-series-insights-reference-query-syntax))

```cs
var jsonQuery = environment.EventQuery("Test")
    .WithSearch(Search.Span(fromDate, toDate))
    .WithLimit(Limit.Top(1, Sort.Descending(Property.TimeStamp)))
    .Where(Filter.And(
        Filter.Equal(Property.Custom("data.type", DataType.String), "Low Level Alert State"),
        Filter.Equal(Property.Custom("data.value", DataType.Double), 1d),
        Filter.Equal(Property.Custom("id", DataType.String), "C032")
    ))
    .ToString();
```

Query events and get JObject

```cs
var jsonObject = await environment.EventQuery("Test")
    .WithSearch(Search.Span(fromDate, toDate))
    .WithLimit(Limit.Top(1, Sort.Descending(Property.TimeStamp)))
    .Where(Filter.And(
        Filter.Equal(Property.Custom("data.type", DataType.String), "Low Level Alert State"),
        Filter.Equal(Property.Custom("data.value", DataType.Double), 1d),
        Filter.Equal(Property.Custom("id", DataType.String), "C032")
    ))
    .ResultsToJObjectAsync();
```

Query events and get typed result

```cs
var myEvents = await environment.EventQuery("Test")
    .WithSearch(Search.Span(fromDate, toDate))
    .WithLimit(Limit.Top(1, Sort.Descending(Property.TimeStamp)))
    .Where(Filter.And(
        Filter.Equal(Property.Custom("data.type", DataType.String), "Low Level Alert State"),
        Filter.Equal(Property.Custom("data.value", DataType.Double), 1d),
        Filter.Equal(Property.Custom("id", DataType.String), "C032")
    ))
    .ResultsToTypeAsync<MyEvent>();
```