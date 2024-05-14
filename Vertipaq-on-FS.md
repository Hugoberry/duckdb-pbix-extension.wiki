Vertipaq data structures backed by the file system are usually located under `C:\Users\{Username}\Microsoft\Power BI Desktop Store App\AnalysisServicesWorkspaces\AnalysisServicesWorkspace_{GUID}\Data\{GUID}.db` for the opened pbix file.

`{Table} ({TableID}).tbl` folders contains the following
- `#.{Table} ({TableID}).Column ({ColumnID}).dictionary` file for all the HASH encoded columns
- `#.H${Table} ({TableID})${Column} ({ColumnID}).hidx` hash index files for all the VALUE encoded columns
- `{PartitionID}.prt` partition  folder with:
  * `#.{Table} ({TableID).{Column} ({ColumnID}).0.idf` column data storage file
  * `#.{Table} ({TableID).{Column} ({ColumnID}).0.idfmeta` column data storage metadata file

`H${Table} ({TableID})${Column} ({ColumnID})$({SystemTableID}).tbl` hierarchy folders
- `{PartitionID}.prt`
  * `#.H${Table} ({TableID})$Column ({ColumnID}).{ID_TO_POS|POS_TO_ID}.0.idf` Column Hierarchy Position–to–Identifier or Identifier–to–PositionFile
  * `#.H${Table} ({TableID})$Column ({ColumnID}).{ID_TO_POS|POS_TO_ID}.0.idfmeta`

`R${Table} ({TableID})${Relationship} ({RelationsipID})$({SystemTableID}).tbl` relationship folders
- `{PartitionID}.prt`
  * `#.R${Table} ({TableID})${Relationship} ({RelationsipID}).INDEX.0.idf` Relationship Index File
  * `#.R${Table} ({TableID})${Relationship} ({RelationsipID}).INDEX.0.idfmeta`

`U${Table} ({TableID})${Hiearchy} ({HierarchyID})$({SystemTableID}).tbl` user defined hierarchy folders
- `{PartitionID}.prt`
  * `U${Table} ({TableID})${Hiearchy} ({HierarchyID}).{CHILD_COUNT|FIRST_CHILD_POS|MULTI_LEVEL_ID|PARENT_POS}.0.idf`
  * `U${Table} ({TableID})${Hiearchy} ({HierarchyID}).{CHILD_COUNT|FIRST_CHILD_POS|MULTI_LEVEL_ID|PARENT_POS}.0.idfmeta`


> `#` is an internal version number the system assigns to each version of this object. This version number does not have to match the version number of other objects in the same model.
> 
> `.0.` is the segment number

## Example
Here is an example of file setup for a model with a single table `Fruit RLE` and two columns `Qty` and `Type`:
```
│   0.CryptKey.bin
│   metadata.sqlitedb
│
├───Fruit RLE (427).tbl
│   │   0.Fruit RLE (427).Type (430).dictionary
│   │   1.H$Fruit RLE (427)$Qty (431).hidx
│   │
│   └───432.prt
│           0.Fruit RLE (427).Qty (431).0.idf
│           0.Fruit RLE (427).Qty (431).0.idfmeta
│           0.Fruit RLE (427).Type (430).0.idf
│           0.Fruit RLE (427).Type (430).0.idfmeta
│
├───H$Fruit RLE (427)$Qty (431)$(476).tbl
│   └───479.prt
└───H$Fruit RLE (427)$Type (430)$(459).tbl
    └───462.prt
```