The [samples](https://github.com/NeilMacMullen/kusto-loco/tree/main/samples) folder in the repo contains a set of worked examples:

## Processes

Processes is a CLI application which reads the current list of processes and allows the user to issue KQL queries against them.  Results can be rendered as tables, or charts.

![image](https://github.com/user-attachments/assets/68be99b0-a044-4beb-befe-344fdb86302f)


## ProcessesWPF

A WPF application that reads the current list of processes and allows the user to issue KQL queries against them.  Charts are rendered using ScottPlot.WPF

![image](https://github.com/user-attachments/assets/511daf24-a39a-4760-90cd-aa7a622a7336)



## csvrepl

A CLI repl (read-evaluate-print-loop) that enables the user to load CSV files and issue queries against them.  Results can be displayed as tables or charts.

![image](https://github.com/user-attachments/assets/5af558dc-8812-4dc8-bcf7-22905cf7ab53)



## CustomFunction

CLI application that demonstrates how custom functions can be added to the query engine.

![image](https://github.com/user-attachments/assets/1582ee26-48b6-43ce-b2b6-46e913ae7d97)



## WebApp WebAppClient

A server and CLI client that demonstrate how a client can issue KQL queries to a server and receive the results.

## Blazor-static

A static Blazor site that allows the user to upload a CSV file and issue queries on it.  Results can be renderered as tables or charts

## Blazor-server

A server-hosted Blazor site that allows the user to upload a CSV file and issue queries on it.  The user can also use Copilot assistance to generate results.