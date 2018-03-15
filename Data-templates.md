This page explains the use of the ODYM data templates.
The [ODYM tutorial no. 4](https://github.com/IndEcol/ODYM/blob/master/docs/ODYM%20Example%20and%20Tutorial%20No.%204.%20ODYM_Database.ipynb) shows a simple example of formatting and parsing both table-based and list-based data.

For data in the ODYM structure two Excel templates were created. Each template contains the metadata in predetermined locations and the actual data and uncertainty ranges. Metadata include the aspects/dimensions used and how they are split on rows and columns of the data table. For example, if the field ‘RowIndices’ has only one entry ‘time’ it means that there is only one index level for the rows of the data table. If the field ‘ColumnIndices’ has two entries ‘SSP_Regions_32’ and ‘SSP_Scenarios’ it means that the columns of the data table have a multi-index, with the 32 SSP regions as the top and the five SSP scenarios as the bottom level. The values sheet contains the actual data and their indexing. A similar split holds for the list-type data template.

If the parameters are formatted correctly and their values are given in the same classifications as used for the model run, ODYM is able to parse all data using the index matching information (which dataset index corresponds to which model index letter) contained in the model configuration file. All quantitative information enters the model via parameter template files from the ODYM database.


