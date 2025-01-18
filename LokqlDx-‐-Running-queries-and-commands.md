Pressing SHIFT-ENTER in the query-editor will run the block of text that surrounds the curson.

For example, in this screenshot, positing the cursor anywhere inside the KQL query will cause the entire query to be executed but the *.load* operation will not be run

![image](https://github.com/user-attachments/assets/1868fce8-e637-4972-9261-718d99fc4d68)

However, if the blank lines between the commands and query are removed, pressing SHIFT-ENTER will cause the *.load* command to be run following by executing the KQL query and then the *.save* command

![image](https://github.com/user-attachments/assets/d14a900f-551c-49a7-ac80-53337355e7cc)

The same effect can be obtained by selecting the entire block of text, including blank lines, and pressing SHIFT-ENTER

![image](https://github.com/user-attachments/assets/85d70ba7-c335-4eb9-b0e3-baa7a430d10e)
