# Our Approach

For :1234: Powergrid we decided to use a reliable subset or an intersection of both [specs](https://www.w3.org/TR/2011/WD-css3-grid-layout-20110407/) that works consistently in IE11 and modern browsers.

![image](https://user-images.githubusercontent.com/4261252/43101868-1a1a63ba-8e8f-11e8-8dd2-5309f5ad5f06.png)

But we also compensate for missing features like grid gutters and auto placement of grid cells.

This approach is an alternative to existing solutions in popular libraries like [MDC](https://material.io/develop/web/components/layout-grid/) to fall-back to the flex box. 

# Placing items in the grid
Now let's see how we can place the items/cells in the grid. In powergrid we mainly have four properties for an item to be placed in the grid created: column start, column span, row start, and row span. But before placing the items we need a grid structure i.e no. of rows and columns as well their size specification. To edit or configure the grid, we have a nice interface or we can also configure it using JSON. This can be done by clicking anywhere in the grid. You can select the number of rows, columns and their respective sizes to form a grid structure. After having a grid structure, we now require to place items/cells in that grid. From the same interface we can select the number of cells/items to be placed in the grid and then after choosing a particular cell we can set its following properties:
* Column Start: This specifies a grid item’s start position within the grid columns.
* Column Span: This specifies the number of columns a cell should occupy.
* Row Start: This specifies a grid item’s start position within the grid rows.
* Row Span: This specifies the number of rows a cell should occupy.  

Other than above properties we can also align and justify the item according to our need. Stretch, Start, End, and Center are the values that can be assigned to align and the justify property of the cell. Also if we have case where the cells are overlapping each other, we can set its order and decide which cell should be seen in that case.       

![image](https://user-images.githubusercontent.com/40471992/50476182-3570e100-09ed-11e9-94a6-68815db34972.png)
