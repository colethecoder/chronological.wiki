Once you have a Connection object you can then retrieve a list of available Environments (IEnumerable<Environment>):

```cs
var environments = await connection.GetEnvironmentsAsync();
```

This is using the [Get Environments API](https://docs.microsoft.com/en-us/rest/api/time-series-insights/time-series-insights-reference-queryapi#get-environments-api)

You can also create an Environment object directly if you have the FQDN for the environment and an access token from another source:

```cs
var environment = new Environment(YourEnvironmentFqdn, YourAccessToken);
```

An Environment object can then be used to get the availability of data:

```cs
var availability =  await environment.GetAvailabilityAsync();
```

This is using the [Get Environment Availability API](https://docs.microsoft.com/en-us/rest/api/time-series-insights/time-series-insights-reference-queryapi#get-environment-availability-api)


