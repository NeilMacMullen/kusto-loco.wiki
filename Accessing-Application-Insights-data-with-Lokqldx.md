[Lokqldx](Lokqldx) can issue KQL queries to ApplicationInsights resources and render the results locally using the **.appinsights** command

```kql 

.set tenantid 1eb4...
.set rid /subscriptions/3f57a...
.set svc "$tenantid:$rid"
.set timescale 1d

.appinsights $svc $timescale
exceptions
| summarize count() by bin(timestamp,1d)
| render columnchart
``` 
![image](https://github.com/user-attachments/assets/7ca3a90d-d97e-42aa-b693-8ecdd734a009)

## command format
**.appinsights** requires two parameters and must be followed by the query to issue to the resource
- Rid.  This is the resource id of the application-insights resource
- Timeframe.  This is the time-range for the query.  The parameter may be specified using KQL syntax, i.e. "14d" for 2 weeks or "6h" for 6 hours.

The resource-id may optionally be prefixed with a *tenant-id* as shown above.  This may be useful if you have multiple Azure accounts on different tenants and are currently logged into a tenant other than the owner of the application insights resource.


## Obtaining resource-ids

Resource-ids can be obtained by navigating to the application-insights resource in the Azure portal.  Go to the "Overview" blade and then click on "JSON View" (at top right).  The Resource ID can be copied from the displayed JSON.

Since resource-ids are long and unwieldy, it's usually more convenient to use the **.set** command to save these to a variable as in the example above.  You can set these variables in the Workspace or Application startup scripts (see Preferences) for easier reuse.

## Prompting for table and column names
The editor is preloaded with application-insight table and column names.  
- Pressing '[' in the block immediately after a **.appinsights** command will display the list of known tables.  
- Once a table has been entered, pressing '@' will display a list of columns appropriate for that table.

## Rendering 

Lokqldx is capable of rendering more chart types than application insights.  For example, lokqldx can render results as a linechart.  The easiest way to accomplish this is to:
- issue the appinsights query without a render operator
- **.materialize** the result into a local table 
- query the local table with a render operation to get the desired visualisation.

