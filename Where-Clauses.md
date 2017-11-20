There are two approaches you can use to build Where clauses in Chronological. Filter objects or predicate strings

## Filter Objects

The simplest is Equal:

```cs
.Where(Filter.Equal(Property.Custom("data.type", DataType.String), "State")))
```

Multiple Filter objects can be applied using an And i.e.

```cs
.Where(Filter.And(
                Filter.Equal(Property.Custom("data.type", DataType.String), "State"),
                Filter.Equal(Property.Custom("data.value", DataType.Double), 1d),
                Filter.Equal(Property.Custom("id", DataType.String), "C032")
            ))
```

## Predicate Strings

Tthese are strings that match the input you might use on the Time Series Insights web UI.

```cs
.Where("[data.type] = 'Low Level Alert State'")
```