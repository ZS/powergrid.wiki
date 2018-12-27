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

# Using Powergrid in javascript
We have more ways of using :1234: Powergrid besides the demo page. 
Powegrid styles are generated with our major module `powegrid.js`. This enables to use it in nodejs in your project as part of a build process or in js playgrounds like `jsfiddle` or `CodePen`.

Checkout an [example](http://jsfiddle.net/w0s4xmc0/25167/).

You can follow this steps.

### Include powergrid script and optionally add decorative styles 
```html
<script src="https://zs.github.io/powergrid/powergrid.umd.js"></script>
<style>
/* General styles */
body,
html {
  padding: 0;
  margin: 0;
  height: 100%;
  min-height: 100%;
  background: rgba(50, 50, 50, 0.5);
  font-family: Roboto, Arial, Helvetica, sans-serif;
}

.fluid {
  width: 100%;
  height: 100%;
  overflow:auto; /* this helps to stretch container */
}

/* Decorate cells for better identification */
#grid {
  background: transparent;
}

#grid>div {
  background: white;
  padding: 10px;
  border: 1px solid #c0c0c0;
  box-shadow: 1px 1px 1px #000;
  border-radius: 10px;
  color: #000;
  text-shadow: 1px 1px #c0c0c0;
  margin: 5px;
  cursor: pointer;
}

#grid>div:nth-child(n+1) {
  background: rgba(0, 255, 0, 0.5);
  border: 1px solid green;
}

#grid>div:nth-child(2n) {
  background: rgba(0, 255, 255, 0.5);
  border: 1px solid lightblue;
}

#grid>div:nth-child(3n) {
  background: rgba(0, 0, 255, 0.5);
  border: 1px solid blue;
}

#grid>div:nth-child(4n) {
  background: rgba(255, 0, 255, 0.5);
  border: 1px solid purple;
}

#grid>div:nth-child(5n) {
  background: rgba(255, 0, 0, 0.5);
  border: 1px solid red;
}

#grid>div:nth-child(6n) {
  background: rgba(255, 127, 0, 0.5);
  border: 1px solid orange;
}

#grid>div:nth-child(7n) {
  background: rgba(255, 255, 0, 0.5);
  border: 1px solid yellow;
}

#grid>div:nth-child(8n) {
  background: rgba(0, 255, 0, 0.5);
  border: 1px solid green;
}
#grid>div:nth-child(n).selected-grid{
  border: 2px dashed black;
}
</style>
```

### Set a configuration
```javascript
var config = {
	name: 'Power Grid',
	version: '0.1.0',
	url: 'https://github.com/ZS/powergrid/',
	cols: ['minmax(max-content,1fr)', '1fr', '100px', '100vw'],
	rows: ['minmax(max-content,1fr)', 'minmax(max-content,1fr)', 'minmax(max-content,1fr)'],
	align: 'center',
	justify: 'end',
	cells: [
		{
			text: '1231231231'
		},
		{
		},
		{
		},
		{
		},
		{
			col: 1,
			colSpan: 4
		},
		{
			align: 'center',
			justify: 'end'
		},
		{
			row: 2,
			rowSpan: 2,
			order: 1
		},
		{
		},
		{
		},
		{
		},
		{
		},
		{
		}
	],
	prefix: 'pg-',
};
```

### Generate CSS styles dynamically
```javascript
var css = powergrid.toCss(config);
var style = document.createElement('style');
style.setAttribute("rel", "stylesheet");
style.innerHTML = css;
document.body.append(style);
```
### Add a grid html
```html
<div class="pg-grid fluid" id="grid">
    <div class="pg-col-span-2">Big-image</div>
    <div class="pg-col-3">Small-image</div>
    <div class="pg-col-1 pg-row-2">Small-image</div>
    <div class="pg-col-2 pg-row-2 pg-col-span-2">Big-image</div>
    <div class="pg-col-1 pg-row-3">Small-image</div>
    <div class="pg-col-2 pg-row-3">Small-image</div>
    <div class="pg-col-3 pg-row-3">Small-image</div>
</div>
```

You should get something like this. Enjoy :v: 

![image](https://user-images.githubusercontent.com/40471992/50474686-f7bd8980-09e7-11e9-8a87-07eb08470fd1.png)