```cs
var json2 = await onlyEnvironment.EventQuery("Test")
    .WithSearch(Search.Span(availability.ToDateTime.AddDays(-2), availability.ToDateTime))
    .WithLimit(Limit.Top(1, Sort.Descending(Property.TimeStamp)))
    .Where(Filter.And(
        Filter.Equal(Property.Custom("data.type", DataType.String), "Low Level Alert State"),
        Filter.Equal(Property.Custom("data.value", DataType.Double), 1d),
        Filter.Equal(Property.Custom("id", DataType.String), "C032")
    ))
    .ResultsToJObjectAsync();
```