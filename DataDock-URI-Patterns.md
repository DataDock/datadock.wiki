DataDock uses some basic patterns for generating URIs.

# Repository Root namespace

* `http://datadock.io/{org}/{repo}/` - the root namespace for the linked data in a given DataDock repository where {org} and {repo} are the GitHub organsiation (or user) identifier and the repository identifier respectively.
  * id/ - the namespace for all resource identifiers
  * page/ - the namespace for the HTML representation of resources
  * data/ - the namespace for the RDF respresentation(s) of resources

# Identifier schemes

Under the id/ path there are separate identifier schemes for *definitions* (RDF properties and types) and *data entities* (the RDF resources created from your CSV data).

* `http://datadock.io/{org}/{repo}/id/` - the root for all identifiers
  * definition/ - the root for identifiers of RDF properties and types used by the datasets in the repository
  * resource/ - the root for identifiers of data entities
    * {dataset}/row_{row number} - the default row-number based identifier for data entities
    * {column}/{cell value} - the default column-value based identifier for data entities

Note that definition and column-value-based data entity URI schemes do not include the name of the individual datasets in their patterns. This is deliberate as the aim is to allow definitions and data entities to be combined across multiple datasets in the same repository as easily as possible. When data entity identifiers are based on the CSV row number however the dataset identifeir is inserted into the pattern to prevent the entities from row 1 of each dataset all getting merged together.

# Default 