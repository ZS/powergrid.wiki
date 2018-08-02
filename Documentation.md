# Our Approach

For :1234: Powergrid we decided to use a reliable subset or an intersection of both [specs](https://www.w3.org/TR/2011/WD-css3-grid-layout-20110407/) that works consistently in IE11 and modern browsers.

![image](https://user-images.githubusercontent.com/4261252/43101868-1a1a63ba-8e8f-11e8-8dd2-5309f5ad5f06.png)

But we also compensate for missing features like grid gutters and auto placement of grid cells.

This approach is an alternative to existing solutions in popular libraries like [MDC](https://material.io/develop/web/components/layout-grid/) to fall-back to the flex box. 

# Aligning items in the grid
...


# Using Powergrid in javascript
We have more ways of using :1234: Powergrid besides the demo page. 
Powegrid styles are generated with our major module `powegrid.js`. This enables to use it in nodejs in your project as part of a build process or in js playgrounds like `jsfiddle` or `CodePen`.

Checkout an [example](http://jsfiddle.net/w0s4xmc0/25167/).

You can follow this steps.

Include script and add styles
```html
<script src="https://zs.github.io/powergrid/powergrid.umd.js"></script>
<style>
</style>
```

Set a configuration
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

Generate CSS styles dynamically
```javascript
var css = powergrid.toCss(config);
var style = document.createElement('style');
style.setAttribute("rel", "stylesheet");
style.innerHTML = css;
document.body.append(style);
```