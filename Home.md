<div align="center">
<img src="https://raw.githubusercontent.com/evrencoskun/TableViewSample/master/art/Logo-5.png" >

#### Welcome to the Documentation of the TableView library.
</div>

### What is the TableView? 
TableView is a powerful open-sourced Android library for displaying complex data structures and rendering tabular data composed of rows, columns and cells.

### Why TableView? 

* #### What the benefits are compared to an android Gridview or TableLayout?
If you need to implement a dynamic dashboard which will be using a large amount of data like (100k+ lines), then TableLayout is not the best solutions. Because it needs to create all views before showing on the screen. This causes large memory usage. On the other hand, TableView is a kind of advanced RecyclerView. It handles performance issues more than TableLayout thanks to the recycling mechanism of the RecyclerView.

* #### What's different from a Recyclerview with a GridLayoutManager?
One of the drawbacks of the GridLayoutManager, the grids are constant and can't be resized. On the other hand, TableView calculates each column width according to the largest one. So, you don't have to set a constant column width value. ( You can also set constant width value for the desired column using TableView helper functions.) 

<p align="center">
      <img src="https://raw.githubusercontent.com/evrencoskun/TableViewSample/master/art/structure.png">
</p>

* #### Features

  - [x] Each column width value can be calculated automatically considering the largest one
  - [x] Setting your own model class to displayed in a table view easily.
  - [x] TableView has an action listener interface to listen to user touch interaction for each cell.
  - [x] TableView columns can be sorted in ascending or descending order.
  - [x] Hiding & Showing the row and the column is pretty easy. 
  - [x] Filtering by more than one data.
  - [x] Pagination functionality.
  - [x] Support from Android API 14 upwards

