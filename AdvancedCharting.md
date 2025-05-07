In some cases you may wish to control chart visualisations directly.

## Axis ordering

By default, the renderer attempts to assign columns in the query result to axes on the chart in a way that makes most sense.  For example, given two numeric columns and a string column, the string column will be assumed to be the series name.  Sometimes this leads to unwanted behaviour. 

The `scottplot.axisorder` setting can be set to `explicit` to override this behaviour.  When the "explicit" setting is used, columns will be used in the order *x,y,series*.

## Color assignment

By default, colors 