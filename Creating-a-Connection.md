To use the API you first have to create a connection using the Active Directory details for your instance:

```cs
var connection = new Chronological.Connection(YourApplicationClientID,
                YourApplicationClientSecret, YourTenant);
```