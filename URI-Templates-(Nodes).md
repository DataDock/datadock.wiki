If your data contains many repeating values in a single column, or across different datasets, you may wish to define these values as "Nodes" by setting them up as **URI Templates** 

After selecting a CSV spreadsheet to upload, fill out the basic dataset details and identifier options as normal. Then:

1. Column Definitions tab

Set the column that contains the repeating values as a `URI Template` 

2. Advanced Tab

Check the URI Template that has been provided by DataDock for this column, and amend if you wish. Make sure to keep the column name in curly braces in your URI Template - as this acts as the hook for the data in your spreadsheet to be converted into nodes.

3. (optional) Select other columns to attach to this new node

If you have other columns that directly relate to your node rather than the row's record, you can adjust the **Parent Node** drop down.

For example, you may have selected "Director ID" as a node by setting it to a URI Template. If you then have a column called "Director Name", you would want to set this column's Parent Node to the Director ID node rather than the default node, as this will result in better quality Linked Data.

4. Publish your data as normal.

DataDock will take your raw CSV data and process it into RDF Linked Data. When you explore your converted data in your data portal, you'll see that each of your records now have links to other resources instead of plain values where you set up your nodes. When you click through to one of these nodes, you can see links back to all the records that had reference to that particular node.

