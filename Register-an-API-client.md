You can use following PowerShell script to register a new API client.
It returns a **client id** and **client secret** that you can use for OAuth to call the REST-API.

```powershell
# Only run if the SqlServer module isn't installed yet.
# https://docs.microsoft.com/de-de/sql/powershell/download-sql-server-ps-module
Install-Module -Name SqlServer

$connectionString = "Server=<sqlserver-instance>;Database=EventManagement;User=<user>;Password=<password>"
$clientName = "<your-client-name>"
$clientId = [System.Guid]::NewGuid().ToString()
$clientSecret = [System.Guid]::NewGuid().ToString("N")

# The NuGet package may be only available if you have run `dotnet restore` for the Event Management backend project once before
Add-Type -Path $env:USERPROFILE\.nuget\packages\identityserver4\2.4.0\lib\netstandard2.0\IdentityServer4.dll
# Get a SHA256 hash for the client secret
$clientSecretHash = [IdentityServer4.Models.HashExtensions]::Sha256($clientSecret)

# Escape '=' in the SQL parameter value
$clientSecretHash = $clientSecretHash.Replace("=","'+CHAR(61)+'")
$parameters = @("clientId='$clientId'", "clientName='$clientName'", "clientSecretHash='$clientSecretHash'")
# Add the new client to the database
Invoke-Sqlcmd -Query "insert into [dbo].[Clients] values (`$(clientId), `$(clientName), `$(clientSecretHash), 1, getdate(), getdate())" -Variable $parameters -ConnectionString $connectionString

Write-Host "Client ID: $clientId`nClient Secret: $clientSecret"
```

You can then use the script [get-access-token.ps1](https://gist.github.com/doeringp/20c6508cd088aaa86ffab4f7e9640380) to get an access token from your Event Management instance via OAuth:
```powershell
get-access-token.ps1 -OpenIdAuthority "https://<your-instance-url>" -ClientId $clientId -ClientSecret $clientSecret -Scopes "eventmanagement:admin"
```

Then you can call the API using the access token:
```powershell
curl -H "Authorization: Bearer <your-access-token>" "https://<your-instance-url>/api/events"
```