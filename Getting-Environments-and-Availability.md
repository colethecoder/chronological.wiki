Once you have a Connection object you can then retrieve a list of available Environments ():

```cs
var environments = await connection.GetEnvironmentsAsync();
```

You can also create an Environment object directly if you have the FQDN for the environment and an access token from another source:

```cs
var environment = new Environment(YourEnvironmentFqdn, YourAccessToken);
```

