![1355890 (1)](https://user-images.githubusercontent.com/85708751/173955554-e9711258-c552-4cfe-80d8-d2680331107d.png)
# File formats
### The following formats are supported as input or output for PAReTT:
- Files (lists of species) need to be placed in the same directory (working directory) in which you are executing the code.
- Although it is recommended to add the file extension when specifying input, PAReTT is able to handle just a name as input proved the file is in the correct format

### 1. **'.txt'** - Plain text (tab delimited)

INPUT:
>A plain text file, normally tab delimited, that can contain a list of species in one column without any headings.

OUTPUT:
>A plain text file is written as output from generating a Time Tree from a list of species in the event that any names were replaced or omitted.

### 2. **'.csv'** - Comma separated value 

INPUT:
>Serves as input for the **Validate Data** option. Takes a .csv file as input, from the batch divergence time function, to check for and amend missing values. 

OUTPUT:
>Used to write data that is in a data frame to a file that can be read as a table/spreadsheet. Typically has headers/labels for each column. Also serves as input for the **Validate Data** option.

### 3. **'.jpg'** - Picture

OUTPUT:
>A picture file format used to store the graphic output from getting the **Evolutionary Timeline** for a species or the **Time Tree** for a list of species.

### 4. **'.nwk'** - Newick tree file

OUTPUT:
>Newick format used for phylogenetic trees, in this case a **Time Tree** where branch lengths represent the divergence times or time to a most recent common ancestor. This file is generated with the **Time Tree** option and can be read and viewed under the **Validate Data** option.
   

