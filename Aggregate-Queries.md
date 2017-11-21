```cs
var aggregates = await environment.AggregateQuery("test")
    .WithSearch(Search.Span(fromDate, toDate))
    .WithAggregate(Aggregate
        .UniqueValues(Property.Custom("data.type", DataType.String), Limit.Take(10))
        .WithAggregate(Aggregate
            .DateHistogram(Property.TimeStamp, Breaks.InDays(1))
                 .WithMeasure(Measure
                     .Maximum(Property.Custom("data.value", DataType.Double)
                 )
            )
        )
    )
    .Where(Filter.Equal("id = 'C032'")
    .ResultsToAggregateQueryResultAsync();
```