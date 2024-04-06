Announcement

KustoLoco allows you to use Microsoft's Kusto Query Language (KQL) to search and transform in-memory data.  If you've ever wanted to expose query capability in your own application but balked at the idea of writing your own query expression evaluator or persuading your users to use SQL then KustoLoco may be for you.

KQL allows for flexible and powerful queries using a "pipe" syntax...

Some examples
```
products | where Description contains 'laptop' and Price < 2000  | order by Price | take 10

products | extend PriceTier=bin(Price,100) | summarize count() by Category,PriceTier
```

Setting up a query context is simple:

```CSharp
  var context = new KustoQueryContext();
 // load your data into a set of records/POCOs...return
 context.AddTableFromVolatileData("data", myData);
 ``



Results of queries can be transformed into a variety of forms

```CSharp
var results = await context.RunQuery(queryString);

// create a datatable to dump into a datagrid
var datatable = results.ToDataTable();

// If you know the shape of the result you can deserialize to DTOs
// Eg "data | summarize Oldest=max(Age),Youngest=min(Age) by Country"
var ageData = result.DeserializeTo<CountryAges>();

CsvLoader.Save(path,result);

// You can also create HTML charts using the 'render' command
var htmlString = KustoResultRenderer.RenderToHtml(result);

```


