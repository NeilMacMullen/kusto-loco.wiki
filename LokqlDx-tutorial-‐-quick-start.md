# 5 minute quick start

This tutorial is intended to show you the very basics of loading, querying and and saving data within LokqlDx.  

## Loading the example workspace

### If you installed lokqldx via  setup.exe 

Use File->Workspace and open the "lokqldx-tutorials" folder in your documents folder

<img width="445" height="232" alt="image" src="https://github.com/user-attachments/assets/bcfa2241-fed4-4133-aa14-6fddef9f947a" />

Alternatively you can find the tutorials by searching for "Lokqldx Tutorials Folder" 
<img width="765" height="497" alt="image" src="https://github.com/user-attachments/assets/a1e3e97a-486b-4635-88ea-d41c27be3fa1" />

Or you can download them directly from the [Releases](https://github.com/NeilMacMullen/kusto-loco/releases) page.

Open the folder and double-click on the *quickstart* file: 

<img width="716" height="318" alt="image" src="https://github.com/user-attachments/assets/41417364-044d-428f-87a5-ed74fdc4e94c" />

### If you built lockqldx from source
You can obtain the material from the [tutorials](https://github.com/NeilMacMullen/kusto-loco/tree/main/docs/tutorials) section of the repository.

Note you'll need to download both the *quickstart.lokqldx* workspace and the *traffic.csv* dataset and store them in the same folder.

Open the lokqlDx application and use the "File->Open Workspace" menu to load the *quickstart* workspace.


## Confidence check 

After loading the application, you should see something like this...
![image](https://github.com/user-attachments/assets/b25d3829-9d70-46a6-a9e7-1889fc1ee8dd)



## Executing commands 

The section on the top left is the *query editor* where you can enter and execute commands and KQL queries.

*Commands* are distinguished by starting with a leading period.  *KQL queries* are simply entered "in-line" and can span multiple lines long as they don't contain a blank line.

To *execute* a command or query, you can move the text cursor to any position on any non-blank line and press the SHIFT and ENTER keys at the same time.  (For more information see [running queries and commands](https://github.com/NeilMacMullen/kusto-loco/wiki/LokqlDx-%E2%80%90-Running-queries-and-commands).)

Let's start by clicking on the `print "Hello KQL"` line to position the text cursor then pressing SHIFT-ENTER.

You should notice that the section of the display on the right now shows "hello KQL"
![image](https://github.com/user-attachments/assets/61071df6-eb68-4c32-8234-c05f3aa8bfec)
That's because `print` is a KQL "query" that simply returns a single-cell result containing the object that was passed in.  The *data* display is actually a datagrid and `print_0` is the name of the column that the print function generates.

## Loading data

Data is generally loaded into lokqlDx using the `.load` command.   When a workspace is loaded, the default "working directory" is set to the folder that contains the workspace so a relative path such as "traffic.csv" will refer to a file contained in the same folder as the workspace.  You can use fully-qualified paths or even drag-and-drop a data file into the query editor to generate a `.load` command that contains the path to the file but in this case we'll just use the supplied data file.

Move the cursor over the `load` command and press SHIFT-ENTER to execute it.

At the bottom of the screen you should see output like this...

![image](https://github.com/user-attachments/assets/4d48efe0-8208-4f82-9b79-8d18babcdaf3)

That tells us the CSV file was correctly loaded into an internal table called "traffic".  By default table-names are simply generated  from the file-name but you can change this by supplying a second parameter to the `.load` command which is the desired table name.

lokqlDx will attempt to *infer* the types of columns in a CSV file rather than treating them all as strings so we can start working with the data straight-away. You can check the names and types of each of the columns by executing the `traffic | getschema` query...

![image](https://github.com/user-attachments/assets/82640fb4-8146-4f49-a085-4ea3867b38ef)

To see the data in the table you can simply execute the table-name as a query (`traffic`) 

![image](https://github.com/user-attachments/assets/afd96b5d-7130-4fe6-a7b0-1de95daf3335)


## Drawing charts

lokqlDx can generate charts from the KQL `render` command.  If you execute this query:
```KQL
# plot distance covered by vehicle type
traffic
| summarize TotalDistance = sum(Distance)
  by Year,Vehicle
| project Year,TotalDistance,Vehicle
| render linechart
```
you should see this chart 

![image](https://github.com/user-attachments/assets/418b8243-6818-4235-887a-3adddd385c26)

Unsurprisingly there was a big dip in motor traffic during 2020 !

This isn't intended to be a tutorial on KQL but if you're curious about what's going on here, the `summarize` command is adding together the `Distance` value for all rows with the same combination of `Year` and `Vehicle` then we're re-ordering the columns using the `project` operator and finally using the `render` command to generate the chart.

Although we've generated a chart, the underlying *data* is still available.  In fact if you click on the *Data* tab view you can see it...

![image](https://github.com/user-attachments/assets/a1aca645-29a2-4481-9dc8-ed9dd362c4b6)

## Saving data 

lokqlDx remembers the results of the last query you ran and many commands implicitly refer to this.

If you execute the `.save c:\temp\distance_by_vehicle_type.csv` command after running the chart query, you should see that a new csv file is created at the specified path and that it contains the same data as shown in the *Data* display.


