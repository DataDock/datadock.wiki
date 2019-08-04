URI templates allow you to make a column that creates a new [child resource](creating-child-resources) from a column which does not contain URIs. A URI Template is a URI with some replaceable elements in it, these replaceable parts are wrapped in curly braces `{like_so}`.

When you set a column's datatype to "URI Template" on the *Column Definitions* tab, then you can use the *Advanced* tab to change the URI Template for that column. By default DataDock will create a URI Template starting with the URI for identifiers in your Datadock repository, followed by the column ID and then a replaceable element that inserts the value from the column. So if the column ID is "name", DataDock will generate a template `http://datadock.io/owner/repo/id/resource/name/{name}`. When the CSV data is processed for each row, the `{name}` part of the template will be replaced by the value in that column. So if the CSV data looks like this:

| name |
|------|
| Andy |
| Belinda |

Then URIs generated would be `http://datadock.io/owner/repo/id/resource/name/Andy` and `http://datadock.io/owner/repo/id/resource/name/Belinda` for the first and second rows respectively.

By editing the URI Template, it is possible to specify a URI that links to a dataset in your own DataDock repository or in that of another user or even link to any Linked Data resource on the web!
