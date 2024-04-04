
Using the query engine from within an application is generally straightforward and follows a consistent pattern.

1. Create a KustoQueryContext that will hold the set of tables that describe your data
2. Add tables to the context
3. Issue a KQL query
4. Do something with the result of the query.
5. Goto 3

For trivial cases such as querying sets of records, the ContextHelper factor can be used.

Here's an example of reading a CSV file, running a query and rendering the result as an html chart....

``` CSharp
var table = CsvLoader.LoadTable(path,"mytable");
var context = KustoQueryCOntext.FromTables(table);
var result =  context.RunQuery("mytable | summarize count() by Name | render piechart");
var counts = result.DeserializeTo<MyNameCount>();
var dataTable = result.ToDataTable();
var html = KustoResultRenderer.RenderToHtml(result);
``` 

Tables can easily be generated from:
- C# records or POCOs 
- A number of standard file formats including
  - CSV
  - Parquet
  - JSON
  - Text
- code-based injection via the TableBuilder class



