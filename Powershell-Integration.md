## To build the cmdlet.

- `dotnet publish pskql.csproj`
- cd to the publish folder
- `Import-Module .\pskql.dll` 

## Running 

`ls | query-kql -query "data | project Name,Length"`