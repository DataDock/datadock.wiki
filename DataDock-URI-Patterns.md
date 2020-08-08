DataDock uses some basic patterns for generating URIs.

# Repository Root namespace

* `http://datadock.io/{org}/{repo}/` - the root namespace for the linked data in a given DataDock repository where {org} and {repo} are the GitHub organsiation (or user) identifier and the repository identifier respectively.
  * id/ - the namespace for all resource identifiers
  * page/ - the namespace for the HTML representation of resources
  * data/ - the namespace for the RDF respresentation(s) of resources

# Identifier schemes

Under the id/ path there are separate identifier schemes for *definitions* (RDF properties and types) and *row entities* (the RDF resources created for each row in your CSV data).

* `http://datadock.io/{org}/{repo}/id/` - the root for all identifiers
  * `definition/` - the root for identifiers of RDF properties and types used by the datasets in the repository
    * `{column name}` - the default identifier to use for the property that relates the row entity to the value contained in the cell for the column `{column name}`.
  * `resource/` - the root for identifiers of row entities
    * {dataset}/row_{row number} - the default row-number based identifier for row entities
    * {column name}/{cell value} - the default column-value based identifier for row entities

Note that definition and column-value-based row entity URI schemes do not include the name of the individual datasets in their patterns. This is deliberate as the aim is to allow definitions and row entities to be combined across multiple datasets in the same repository as easily as possible. 

When row entity identifiers are based on the CSV row number however the dataset identifier *is* inserted into the pattern to prevent the row entities of each dataset getting merged together based purely on their row in each source CSV file. The logic behind this decision is the assumption that within a single repository a given column name has some specific meaning. and so you will try to ensure that column names are only the same when their values come from the same range of possible values. So if you have a column called "Country" in multiple datasets, the assumption is that any given country will have one (and only one) unique value across all of the datasets that use that column. This means that, to continue our country example, you expect a country to always be referenced in the same manner - for example, by it's formal name, or by an ISO country code, but not by one form in one dataset and another form in another dataset - if that is not the case, you should use different column names where the values for the same entity differ (e.g. "Country Formal Name" and "Country ISO Code").
