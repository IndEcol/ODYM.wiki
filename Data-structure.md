Data on products, processes, and events enter the system model via a data model. System variables and parameters describe mass, stock, flow, composition, lifetime, efficiency, etc. of the system elements. Each system variable _X_ (stock or flow) or parameter _p_ has certain _specifiers_ or _aspects_ for which it is described. The lifetime of goods, for example, depends (at least) on the following aspects: the type of good, the year it was produced, and the region where it is used.

MFA system data have general data structure X(aspect1, aspect2, aspect3, ...). Examples: \
* Lifetime(product, product type, region of use, year of production, scenario)
* Remelting yield (remelting process, chemical element, secondary alloy)
* Trade flow (commodity, year, origin region, destination region, destination sector)

In MFA the use of common classifications is not widely spread, and each project will have its own local classifications. For efficient data handling in larger projects there must be some agreement as to which products, regions, etc. are used.

In ODYM, all different data aspects are described as discrete project-wide classifications.
For example, a list of regions, processes, products, alloys, or waste types is agreed upon. These classifications are stored in a central file. Primary data need to be mapped to this classification, a step that happens outside ODYM. 
Model input data must follow the project-wide classifications for each aspect.

Multi-aspect data can be stored as multidimensional arrays with single index dimensions, (partly) flattened arrays with multiindices, or lists of data indexed by tuples. For the latter two Excel templates and parsing routines were developed as part of ODYM, which allow for using any number of aspects, storing and parsing incomplete and overlapping data, and use of custom order of data and indices. The input data need to be indexed by indices present in the model classification but the exact shape and order is flexible.

Examples are provided on the Data Templates page of this wiki.
