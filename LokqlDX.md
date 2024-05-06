LokqlDX is a simple data explorer that can read CSV and Parquet files, issue queries on them, and render the results or save them back out to file.  A CLI equivalent (lokql) is available for scripting and automation.

![image](https://github.com/NeilMacMullen/kusto-loco/assets/9131337/ef8fd072-db8c-4ba0-8e44-aaca8157d918)

# Quick start

The *Query/command editor* accepts both KQL queries and lokql *commands* which are signalled with a '.' prefix.  Commands/queries must be separated with a blank line but can be run (or re-run) in any order by moving the cursor into them and pressing CTRL-ENTER.


The *.load* command can be used to  load a CSV or parquet file.  The path can be fully qualified or relative to the local workspace data context.  

If a query is run, then data is shown in both the *output* window (as text) and the *datagrid* view.  If the query contains a valid "render" command then it will be rendered in the *chart* view.

Data can be saved using the *.save* command.

# Workspaces

A *workspace* contains the contents of the command window as well any settings.  By default, when creating a new workspace, the working path (for loading and saving) will be set to the folder that contains the workspace file.  Note that reloading a workspace does NOT automatically re-run the commands in the command window.

# Commands

*Commands* are prefixed with '.' and allow various operations from within the command editor.   To run a command place the cursor on the line that contains it and press CTRL-ENTER.

## .help

lists all commands recognised by the application

## .load 

loads data files into tables.  The type of file is inferred from the suffix of the file and by default the table is named after the filename.  If a table of the same name already exists, the load will be skipped unless the -f flag is used.

## .save  

saves the last query result to a file.   The type of file is inferred from the suffix of the file.


 



