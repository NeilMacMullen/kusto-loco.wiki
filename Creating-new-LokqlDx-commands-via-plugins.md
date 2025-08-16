# Writing a LokqlDX Command Plugin

This guide shows how to create a LokqlDx plugin command using the `ILokqlCommand` interface available in the `KustoLoco.PluginSupport` package.  Plugins can be used to extend the functionality of Lokqldx without having to rebuild the application from source.  For example, in the  example below, a new command `.importbinary` is added to the application.



## Overview

A LokqlDx command plugin needs to implement the `ILokqlCommand` interface.  Only two methods are defined in the interface:
- `string GetNameAndVersion()` used to provide an identifying string
- `ICommandProcessor Register(ICommandProcessor processor)` used to register the command handler


## Example: A plugin that reads time,value pairs from a binary file and creates a new table

The example below shows some of the key features for a plugin that reads binary-encoded values from a file and inserts them into a new table.

```CSharp
using CommandLine;
using KustoLoco.Core;
using KustoLoco.PluginSupport;
using System;
using System.Collections.Generic;
using System.Collections.Immutable;
using System.IO;
using System.Threading.Tasks;
using NLog.LayoutRenderers;

public class BinaryFileToTablePlugin : ILokqlCommand
{
    public string GetNameAndVersion() => "binaryfiletotable v1.0";

    public ICommandProcessor Register(ICommandProcessor processor)
    {
        // Register a new command called 'importbinary'
        return processor.WithAdditionalCommand<Options>(RunImportBinary);
    }

    // Options class for command-line arguments
    [Verb("importBinary", HelpText = """
                              Reads a binary file of timestamp,value pairs

                              Examples:
                                .importbinary --file c:\temp\data.bin --table bindata
                              """)]
    public class Options
    {
        [Option('f', "file", Required = true, HelpText = "Path to the binary file.")]
        public string File { get; set; } = string.Empty;

        [Option('t', "table", Required = false, HelpText = "Name of the table to create.")]
        public string Table { get; set; } = "BinaryData";
    }

    // Data model for the table
    public readonly record struct BinaryValue(DateTime Timestamp,double Value);

    // Command handler
    private static async Task RunImportBinary(ICommandContext context, Options options)
    {
        if (!File.Exists(options.File))
        {
            context.Console.Error($"File not found: {options.File}");
            return;
        }

        var values = new List<BinaryValue>();
        await using var stream = File.OpenRead(options.File);
        using var reader = new BinaryReader(stream);
        //the data is encoded a pair of int32s
        //the first is seconds since Unix epoch, the second is a floating point number
        while (stream.Position < stream.Length)
        {
            var seconds = reader.ReadInt32();
            var value = reader.ReadDouble();
            var timestamp=DateTime.UnixEpoch+TimeSpan.FromSeconds(seconds);
            values.Add(new BinaryValue(timestamp,value);
        }

        var table = TableBuilder.CreateFromImmutableData(options.Table, 
                                                         values.ToImmutableArray());
        // Add the data as a table to the QueryContext
        context.QueryContext.AddTable(table);
        context.Console.Info($"Imported {values.Count} values into table '{options.Table}'.");
        
        //finally, show the table
        await context.RunInput(options.Table);
    }
}

```

## Deploying

The plugin should be built as a DLL. A single dll can contain multiple commands. 

LokqlDx expects plugins to live in a folder-structure with each plugin in it's own folder.  The folder-name must be the same as the main dll in the plugin.  For example:
```
C:\kusto\plugins
├───FizzBuzzPlugin
│       FizzBuzzPlugin.dll
│
└───ProcessesPlugin
        ProcessesPlugin.dll
```

It *should* be the case that you only need to copy the main dll containing the command(s) and any non-kusto-related supporting dlls.


## Invoking the command

Set the `Plugins Folder` in the Application Preferences and restart the application.  In the example above it would be set to `c:\kusto\plugins`

Then run the following command in the query window:
```
   .importbinary --file mydata.bin --table MyTable
   ```
This will read the data from `mydata.bin` and create a table named `MyTable` in the query context at which point you can query it...

```
   MyTable | render linechart
```

## Advanced: Registering a Schema

If your command is obtaining data from a remote source and you know the schema in advance and want to make it available for intellisense, you can RegisterSchema to provide a list of table-name,column-name pairs...
```
var schemaText ="""
                tablename,column1
                tablename,column3
                """;
processor.RegisterSchema("importbinary", schemaText);
```

## Further Examples

See the ProcessesPlugin project in the samples folder.