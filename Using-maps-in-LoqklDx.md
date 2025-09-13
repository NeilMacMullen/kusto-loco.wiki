To render maps use

```KQL
render scatterchart with (kind=map)
```

## Column conventions

The map control uses a convention-based approach to using the columns in the query result so you may need to `extend` or `project` columns with the expected names.  Note that column-names are not case-sensitive for the purposes of selection.

### Required 

- **latitude,lat** - the latitude of the point to render (must be a column of *real*)
- **latitude,lon,lng** - the longitude of the point to render (must be a column of *real*)

### Optional Styling columns

- **PinScale** - controls the size of the pin symbols.  The default value is `0.3` which can be changed via the `map.pin.scale` setting.
- **PinFill** - defines the color used to fill pin symbols.  The default value is `ff0000` which can be changed via the `map.pin.fill` setting.
- **PinSymbol** - defines the symbol used for pins.  The default value is `ellipse` which can be changed via the `map.pin.symbol` setting. Valid values are:
  - ellipse
  - triangle
  - rectangle  
- **index,timestamp** - if either of these two columns are present, lines will be drawn between pins to show route.  Note that currently no ordering is done on this column by the map control so you should ensure the rows in your result are already ordered correctly.  The line color is set using the `map.line.pen.color` setting and the default value is `0000ff`
- **series** - if lines are being drawn then defining a **series** column ensures that paths are grouped by series.  
- **tooltip** - allows a tooltip to be placed over pins. Use `extend tooltip=strcat(line1,"\n",line2)` for multi-line tooltips

## Map layers

The default map layer is "OpenStreetMap" but you can change this using the `map.defaultLayer` setting.

## Examples

See the chart-demo project in the tutorials folder.


