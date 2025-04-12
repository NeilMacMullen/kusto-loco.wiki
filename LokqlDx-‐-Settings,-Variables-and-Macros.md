Many aspects of LokqklDx behaviour are controlled by *settings*.  These can be assigned using the `.set` command.  For example:

`.set scottplot.palette amber` - change the default color-scheme for charts

Settings can also be assigned for your own use and can then be used in commands by prefixing with a `$` sign. For example:

```kql
.set age 10d 

mydata 
| where Timestamp > ago($age)
```

Frequently-used settings can be assigned in the workspace or application startup scripts. 

Collections of settings can be invoked together by placing them in a macro...

```
#defines a macro that sets a common chart style
.define mychart
.set scottplot.palette amber
.set scottplot.legend "upperright horizontal"
.end

#invoke the macro to change style
.macro mychart
```

## Listing settings
The `.settings` command can be used to display all current settings.

## Environment variables
Environment variables are automatically imported as settings and are prefixed with "env.".  


