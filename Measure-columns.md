# WARNING: This page documents an as-yet unreleased feature of Datadock.

The *Measure* column type allows you to specify that the value in the column has some additional information that goes with it. Often this additional information is conveyed in the title of the column, for example as shown in the following CSV table:

| Country | Estimated Population 2000 | Estimated Population 2010 | Estimated Population 2020 |
|---------|---------------------------|---------------------------|---------------------------|
| UK      | 59140000                  | 62349000                  | 65762000                  |

Each "Estimated Population" column has a year associated with it in addition to the actual population value and we may want to capture this information in the linked data in some form other than just in the title of the linked data property we use.

If we converted this information using Datadock's standard columns we would end up with a resource for each row (we may choose to use the country as the identifier for this row as it is a unique value in the table), and a property for each column which we can envisage as a simple tree-like structure:

    UK (resource)
     |
     +--- "Estimated Population 2000" --> 59140000
     |
     +--- "Estimated Population 2010" --> 62349000
     |
     +--- "Estimated Population 2020" --> 65762000

The problem for a machine processing this linked data is that the year number is "hidden" inside the property name, and we have a different property for each column even though all of the columns provide population information (just for different years). What we really want is to express a year and population value together and to do that we need an additional resource:

    UK (resource)
     |
     +--- Population --> Measure_1 (resource)
     |                      |
     |                      +--- Year ---> 2000
     |                      +--- Value --> 59140000
     +--- Population --> Measure_2 (resource)
     |                      |
     |                      +--- Year ---> 2010
     |                      +--- Value --> 62349000
     +--- Population --> Measure_3 (resource)
                            |
                            +--- Year ---> 2020
                            +--- value --> 65762000
                           
The Datadock *Measure* column type addresses this issue by providing you with a way to configure the CSV conversion to produce the second type of output rather than the first. For a measure column there are three separate, but related parts: the measure, the value and the facets.

The measure is the additional resource that is created. It is created as a child of the row resource and is connected to the row resource by a property whose URI you can define (it defaults to a URI generated from the column title). This measure resource is the one that the value and the facets will be added to as child properties. As it is another linked data resource, a measure resource also has its own URI which must be defined using a [URI Template](URI-Templates). By default Datadock will generate a URI template using the row number as a unique value, but you can modify this to use another column if you know it is also unique for each row in your CSV file.

The value property is generated from the content of each cell in the measure column (in our example the actual population figures). You can specify the property URI or use the default property provided by Datadock (the default property we suggest is a well-known standard property to use for this kind of data structure). You can also specify the datatype of the value and other features of the value (such as language for a text value) just as you can for values in standard columns.

Facets are optional and you can add one or more facets to a measure column. Each facet consists of a property URI which you must provide yourself; a datatype; and a fixed value. As this is a fixed value, the facet properties for each measure resource generated from the same measure column will always be the same.