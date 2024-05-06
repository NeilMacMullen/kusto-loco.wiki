
Using the query engine from within an application is generally straightforward and follows a consistent pattern.

1. Create a `KustoQueryContext` that will hold the set of tables that describe your data
2. Add tables to the context
3. Issue a KQL query
4. Do something with the result of the query.
5. Goto 3

For trivial cases such as querying sets of records, the ContextHelper factor can be used.

Here's an example of reading a list of processes, running a query and rendering the result into a DataTable for presentation in a GridView....

``` CSharp
var context = new KustoQueryContext();
context.WrapDataIntoTable("processes", processes);
var result = await context.RunQuery("process | where Name contains 'code');
var dataTable = result.ToDataTable();
``` 

Tables can easily be generated from:
- C# records or POCOs 
- A number of standard file formats including
  - CSV
  - Parquet
  - JSON
  - Text
- code-based injection via the TableBuilder class

# Adding data to a context

## From standard file formats

Data can be loaded from a variety of table formats using instances of the ITableSerializer interface.  For example

```CSharp
var settings = new KustoSettings();
settings.Set("csv.trimcells","off"); //allow leading/trailing whitespace in cells
var reporter = new ConsoleProgressReporter(); //send progress and errors to Console.WriteLine

var csvResult = await CsvSerializer.Default.LoadTable(@"c:\kusto\data.csv", "csvdata", reporter,settings);
if (csvResult.Error.IsNotBlank()) {... perform some error handling ...}

var parquetResult = await new ParquetSerializer().LoadTable(@"c:\kusto\data.parquet", "parquetdata", reporter,settings);
if (parquetResult.Error.IsNotBlank()) {... perform some error handling ...}


var context = new KustoQueryContext()
     .AddTable(csvResult.Table)
     .AddTable(parquetResult.Table);

```

## From in-memory data

If the data being passed in will be "owned" by the the context, it is safe to use the `WrapDataIntoTable` method but if you just want to take a snapshot of data which may be mutated outside of the context, the `CopyDataIntoTable` method is safer. 

See [this page](https://github.com/NeilMacMullen/kusto-loco/wiki/Data-lifecycle-and-performance-considerations) for a fuller discussion.



```CSharp
public readonly record struct MyThing(string Name,int Size);
public class MyMutableThing(string Name,int Size);

IReadOnlyCollection<MyThing> myThings = ... create a set of MyThings ...
IReadOnlyCollection<MyMutableThing> myMutableThings = ... create a set of MyMutableThings ...

var context = new KustoQueryContext()
                .WrapDataIntoTable("things",myThings)
                .CopyDataIntoTable("things2,myMutableThings);


```


