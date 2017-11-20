There are two approaches you can use to Where clauses in Chronological.

The first is using Filter objects. The simplest is Equal for example

```cs
.Where(Filter.Equal(Property.Custom("data.type", DataType.String), "Low Level Alert State")))
```

Multiple Filter objects can be applied using an And i.e.

```cs
.Where(Filter.And(
                    Filter.Equal(Property.Custom("data.type", DataType.String), "Low Level Alert State"),
                    Filter.Equal(Property.Custom("data.value", DataType.Double), 1d),
                    Filter.Equal(Property.Custom("id", DataType.String), "C032")
                ))
```

The second is using predicate strings, these are strings that match the input you might use on the Time Series Insights web UI.

```cs
.Where("[data.type] = 'Low Level Alert State'")
```