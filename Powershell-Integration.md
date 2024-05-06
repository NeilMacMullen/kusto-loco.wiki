The *pskql* dll contains a Powershell cmdlet which allows objects to be piped into a KustoLoco table and queried.  The results are emitted as objects to support further pipelining

## Installation

- Download and unzip the latest release
- Navigate to the pskql folder
- Run `Import-Module .\pskql.dll` 


## Basic Queries 

*If no query is supplied the object members are listed*

`ls | edit-kql`

![image](https://github.com/NeilMacMullen/kusto-loco/assets/9131337/ffc015aa-ed19-41fc-9edb-1f144356f85d)


`ls | edit-kql "project Name,Length | order by Length | take 3"`

![image](https://github.com/NeilMacMullen/kusto-loco/assets/9131337/d3db1d18-aaad-466d-8d3f-4bbd41880e9c)

*The summarize* operator is used to aggregate data*

`ls | edit-kql "where Extension != '' | summarize sum(Length) by Extension"`

![image](https://github.com/NeilMacMullen/kusto-loco/assets/9131337/2522d3f0-9b57-4009-a270-8f6fc13d91a1)

*The bin function can be used to count the number of files access across each week*

`ls | edit-kql "summarize count() by bin(LastAccessTime,7d)"`

![image](https://github.com/NeilMacMullen/kusto-loco/assets/9131337/ff0baa46-06ed-424a-a08d-94da43d395b0)

*Results can be rendered in a browser (requires internet connectivity)*

`ls | Edit-Kql "project Name,Length | order by Length | take 10 | render piechart"`  

![image](https://github.com/NeilMacMullen/kusto-loco/assets/9131337/17437b4f-1f64-4672-a022-b6d62498093e)



## Advanced examples

Create some folders named for the last 10 days

`edit-kql -noqueryprefix  "range N from 1d to 10d step 1d | extend D=now()-N | project T=format_datetime(D,'yyyy-MM-dd')" -NoQueryPrefix $true | % {New-Item $_.T -Type Directory }`