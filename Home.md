[TOC]

## biPartite
The biPartite visualization is an extension of bar charts in the sense that it allows visualization of a metric by two variables. The visualization shows the uni-variate metrics for two variables (the two parts) and also the bi-variate metrics (the edges between the parts). Hovering over any of the parts transitions the graph by filtering on that part.

### bP.data
Method to get or set the the data which should be an array of array's or an array of objects. When called with no argument the method returns the data already set.  

    var myBp = viz.bP().data([['x','A',5],['x'.'B',6]])

### bP.fill
Method to set or get the function for determining the fill color of each edge.

    var myBp = viz.bP()
        .data([['x','A',5],['y'.'B',6]])
        .fill(function(d){ return {'x':'red','y':'blue'}[d.primary];))

The fill function will be passed an object ```{primary:,secondary:,...}``` to return a color for it.

### bP.keyPrimary
Method to set or get the function for the primary part for each member of the data array.

    var myBp = viz.bP()
        .data([['x','A',5],['x'.'B',6]])
        .keyPrimary(function(d){ return d[1]})

The default ```keyPrimary``` function is ```d=>d[0]```.

The primary part will be the left part for vertical orientation and top part for horizontal orientation.

### bP.keySecondary
Method to set or get the function for the secondary part for each member of the data array.

    var myBp = viz.bP()
        .data([['x','A',5],['x'.'B',6]])
        .keySecondary(function(d){ return d[0]})

The default ```keySecondary``` function is ```d=>d[1]```.

The secondary part will be the right part for vertical orientation and bottom part for horizontal orientation.

### bP.Value
Method to set or get the function for the value (metric) for each element of the data array. The value returned by the ```value``` function is summed up for each primary and secondary keys to determine the edge size.

    var myBp = viz.bP()
        .data([['x','A',5],['x'.'B',6]])
        .value(function(d){ return d[2]})

The default ```value``` function is ```d=>d[2]```.

### bP.width
Method to get or set the width of the chart. Default is 400 pixels.

### bP.height
Method to get or set the height of the chart. Default is 600 pixels.

### bP.barSize
Method to get or set the size of the bars. This will be the width of the bars for vertical orientation and height of the bars for horizontal orientation. Default is 35 pixels.

### bP.min
The min height (for vertical orientation) or width (for horizontal orientation) of each bar. Default is 0. This useful when labeling the bars as it will make sure that there will be room for label even if it's frequency/metric is 0. 

### bP.orient
Get or set the orientation of the chart, must be one of "vertical" or "horizontal". Default is "vertical".

### bP.pad
Get or set the padding between bars. Useful to see the border's of bars. Default is 0;

### bP.duration
Get or set the duration for the transition on hover.Default is 500.

### bP.edgeOpacity
Get or est the opacity level for the edges. Default is .4;

### bP.bars
When called with no argument, the method returns an object like ```{mainBars:[], subBars:[], edges:[]}``` which is used to draw the parts and edges.

    console.log(viz.bP().data([['x','a',5],['x','b',3],['y','a',2],['y','b',1]]).bars())

### bP.mouseover
The mouseover function used to transition on hover. Can be used to transition multiple biPartite charts upon hover on any one (see [Example II](http://bl.ocks.org/NPashaP/fcb09e2cddbe104e209f457d44f166ca)).

### bP.mouseout
The mouseout function used to transition on exiting a bar. Can be used to transition multiple biPartite charts upon hover on any one (see [Example ||](http://bl.ocks.org/NPashaP/fcb09e2cddbe104e209f457d44f166ca)).

## Gauge

### gg.innerRadius
Gets or sets the radius of the small circle under the needle. Default value is 20.

### gg.outerRadius
Gets or sets the radius of face of the gauge. 

Default value is 150.

### gg.angleOffset
Gets or sets the offset angle for the starting and ending angles. For example when this value is set to 0, the gauge scale will be cover 360 degrees and when set to Math.PI/2, the gauge scale will cover only top half. 

Default value is 0.7.

### gg.labelLocation
Gets or sets the percentage of the outer radius where the tick labels to be place. The radius for the label location will be labelLocation times outerRadius. 

Default is 0.7.

### gg.ticks
Gets or sets the tick positions as an array. 

Default is ```d3.range(0,101,2)```.

### gg.majorTicks
Gets or sets the function used to selec the major ticks from ticks.

Default is ```function(d){ return d%10===0 }```

### gg.minorTickStart
Gets/sets the percentage of the outerRadius where the minor ticks start.

Default is 0.9.

### gg.minorTickEnd
Gets/sets the percentage of the outerRadius where the minor ticks end.

Default is 0.95.

### gg.majorTickStart
Gets/sets the percentage of the outerRadius where the major ticks start.

Default is 0.82.

### gg.majorTickEnd
Gets/sets the percentage of the outerRadius where the major ticks end.

Default is 0.95.

### gg.needleColor
Gets/set the fill color for the needle.

Default is #de2c2c.

### gg.innerFaceColor
Gets/set the fill color for the small circle under the needle in the center.

Default is #999999.

### gg.faceColor
Gets/set the fill color for the face (big disc) of the gauge.

Default is #666666.

### gg.domain
Gets/sets the domain of values. Must be an array of length 2 of the form ```[low, high]```.

Default is ```[0,100]``` .

### gg.duration
Gets/set the duration in milliseconds for transitioning the needle.

Default is 500.

### gg.ease
The ease method to be used for transitioning the needle. Must be one of the options from [d3.ease](https://github.com/d3/d3-3.x-api-reference/blob/master/Transitions.md#d3_ease).

Default is 'cubicInOut'.

### gg.value
Gets/set the value where the needle to be shown when it is initially drawn.

Default is the midpoint of the domain.

### gg.defs
Creates the defs needed for the gradients in the svg. After creating the gg, the defs will have to be created in the SVG before drawing the gauge. The first parameter is the svg element and second parameter is a number used to identify the defs uniquely. If there are multiple gauges with different colors, then the id used for them should be distinct. 

### gg.setNeedle
Moves the needle to the given value.

## Chord


## ch.data

## ch.fill

## ch.chordOpacity

## ch.innerRadius

## ch.outerRadius

## ch.source

## ch.target

## ch.value

## ch.padding

## ch.labelPadding

## ch.labelOrientThreshold

## ch.sort

## ch.startAngle

## ch.chords

## ch.groups

## ch.mouseover

## ch.mouseout

## ch.defs