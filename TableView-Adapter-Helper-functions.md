TableViewAdapter has some helper functions these are;

### To set your data models programmatically.
* `setColumnHeaderItems(@Nullable List<YourColumnHeaderModel> columnHeaderItems)`
* `setRowHeaderItems(@Nullable List<YourRowHeaderModel> rowHeaderItems)`
* `setCellItems(@Nullable List<List<YourCellModel>> cellItems)`
* `setAllItems(@Nullable List<YourColumnHeaderModel> columnHeaderItems, @Nullable List<YourRowHeaderModel> rowHeaderItems, @Nullable List<List<YourCellModel>>
            cellItems)`

### To get your data models
* `getColumnHeaderItem(int position)`
* `getRowHeaderItem(int position)`
* `getCellItem(int columnPosition, int rowPosition)`
* `getCellRowItems(int rowPosition)`
* `getCellColumnItems(int columnPosition)`

### To remove the existing cells
* `removeRow(int rowPosition)`
* `removeRow(int rowPosition, boolean updateRowHeader)`
* `removeRowRange(int rowPositionStart, int itemCount)`
* `removeColumn(int columnPosition)`

### To add new cells
* `addRow(int rowPosition, @Nullable RH rowHeaderItem, @Nullable List<C> cellItems)`
* `addRowRange(int rowPositionStart, @Nullable List<RH> rowHeaderItem, @Nullable List<List<C>> cellItems)`
* `addColumn(int columnPosition, @Nullable CH columnHeaderItem, @NonNull List<C> cellItems)`

### To change the existing cells, row headers and column headers
* `changeRowHeaderItem(int rowPosition, @Nullable RH rowHeaderModel)`
* `changeRowHeaderItemRange(int rowPositionStart, @Nullable List<RH> rowHeaderModelList)`
* `changeCellItem(int columnPosition, int rowPosition, C cellModel)`
* `changeColumnHeader(int columnPosition, @Nullable CH columnHeaderModel)`
* `changeColumnHeaderRange(int columnPositionStart, @Nullable List<CH> columnHeaderModelList)`

### Setting Width or Height programmatically
* `setRowHeaderWidth(int rowHeaderWidth)`
* `setColumnHeaderHeight(int columnHeaderHeight)` 

### and others..
* `getCornerView()`
* `getColumnHeaderRecyclerViewAdapter()`
* `getRowHeaderRecyclerViewAdapter()`
* `getCellRecyclerViewAdapter()`
* `notifyDataSetChanged()`


for more information please check out the class.

