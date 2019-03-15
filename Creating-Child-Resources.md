By default DataDock will create a single resource for each row in the CSV file, this one resource then has properties on it that are defined by the columns in the CSV file.

When you specify that a column type is either "URI" or "URI Template", this column creates a _child resource_. A _child resource_ is a new resource with its own URI identifier and that can have properties of its own.

Once one or more columns are set to type "URI" or "URI Template", you can use the *Advanced* tab to assign the parent for each column. Setting the parent to "default" adds the property for that column to the default row resource. Setting the parent to one of the other URI/URI Template columns will add the property to that resource instead of the row resource.

