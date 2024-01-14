See the CustomFunctions sample

Create a partial function annotated with KustoImplementation 

```
// ReSharper disable PartialTypeWithSinglePart
[KustoImplementation(Keyword = "fizz")]
public partial class FizzFunction
{
}
```

Add a dependency to SourceGeneration

```
   <ProjectReference Include="..\SourceGeneration\SourceGeneration.csproj" OutputItemType="Analyzer" ReferenceOutputAssembly="false" />
```

Add nuget ref to Kusto Language