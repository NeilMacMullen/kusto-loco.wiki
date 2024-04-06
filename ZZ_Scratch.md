Announcement

KustoLoco allows you to use Microsoft's Kusto Query Language (KQL) to search and transform in-memory data.  If you've ever wanted to expose query capability in your own application but balked at the idea of writing your own query expression evaluator or persuading your users to use SQL then KustoLoco may be for you.

KQL allows for flexible and powerful queries using a "pipe" syntax...

Some examples

```KQL
products | where Description contains 'laptop' and Price < 2000  | order by Price | take 10

products | extend PriceTier=bin(Price,500) | summarize count() by Category,PriceTier

products | where LaunchDate > date(1 jan 2023)

products | where Category=='PC' | join reviews on ProductId | summarize Rating=avg(Score) by ProductId | order by Rating

```

Setting up a query context is simple:

```CSharp
// load your data into a set of records/POCOs
var context = new KustoQueryContext()
                  .CopyDataIntoTable("products", productRows)
                  .CopyDataIntoTable("reviews",  reviewRows);

```



result of queries can be transformed into a variety of forms

```CSharp
var result = await context.RunQuery(queryString);

// create a datatable to dump into a datagrid
var datatable = result.ToDataTable();

// If you know the shape of the result you can deserialize to DTOs
// Eg "products | summarize High=max(Price),Low=min(Price) by Category"
var priceRanges = result.DeserializeTo<CategoryPriceRange>();

// Save to file (csv/json/parquet)
CsvLoader.Save(path,result);



//display the result as a pretty Spectre.Console table
var table = new Table();
foreach (var column in result.ColumnDefinitions()) 
    table.AddColumn(column.Name);
foreach (var row in result.EnumerateRows())
    table.AddRow(row.Select(cell=>$"{cell}"));
AnsiConsole.Write(table);


```

You can even  create VegaLite HTML charts using the 'render' command

```CSharp

var query = "products | summarize count() by Category | render piechart with (title='Category counts')
var result = await context.RunQuery(query);
var htmlString = KustoResultRenderer.RenderToHtml(result);
webview.NavigateToString(htmlString);
```

