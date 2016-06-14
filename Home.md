## Layouts
* biPartite


### biPartite
The biPartite visualization is an extension of bar charts in the sense that it allows visualization of a metric by two variables. The visualization shows the uni-variate metrics for two variables (the two parts) and also the bi-variate metrics (the edges between the parts). Hovering over any of the parts transitions the graph by filtering on that part.

#### bP.data
Method to get or set the the data which should be an array of array's or an array of objects. When called with no argument the method returns the data already set.  

    var myBp = dviz.bP().data([['x','A',5],['x'.'B',6]])

#### bP.fill
Method to set or get the function for determining the fill color of each edge.

    var myBp = dviz.bP()
        .data([['x','A',5],['y'.'B',6]])
        .fill(function(d){ return {'x':'red','y':'blue'}[d.primary];))

The fill function will be passed an object ```{primary:,secondary:,...}``` to return a color for it.

#### bP.keyPrimary
Method to set or get the function for the primary part for each member of the data array.

    var myBp = dviz.bP()
        .data([['x','A',5],['x'.'B',6]])
        .keyPrimary(function(d){ return d[1]})

The default ```keyPrimary``` function is ```d=>d[0]```.

The primary part will be the left part for vertical orientation and top part for horizontal orientation.

#### bP.keySecondary
Method to set or get the function for the secondary part for each member of the data array.

    var myBp = dviz.bP()
        .data([['x','A',5],['x'.'B',6]])
        .keySecondary(function(d){ return d[0]})

The default ```keySecondary``` function is ```d=>d[1]```.

The secondary part will be the right part for vertical orientation and bottom part for horizontal orientation.

#### bP.Value
Method to set or get the function for the value (metric) for each element of the data array. The value returned by the ```value``` function is summed up for each primary and secondary keys to determine the edge size.

    var myBp = dviz.bP()
        .data([['x','A',5],['x'.'B',6]])
        .value(function(d){ return d[2]})

The default ```value``` function is ```d=>d[2]```.

#### bP.width()
Method to get or set the width of the chart. Default is 400 pixels.

#### bP.height()
Method to get or set the height of the chart. Default is 600 pixels.

#### bP.barSize()
Method to get or set the size of the bars. This will be the width of the bars for vertical orientation and height of the bars for horizontal orientation. Default is 35 pixels.

#### bP.min
The min height (for vertical orientation) or width (for horizontal orientation) of each bar. Default is 0. This useful when labeling the bars as it will make sure that there will be room for label even if it's frequency/metric is 0. 

#### bP.orient
Get or set the orientation of the chart, must be one of 'vertical" or "horizontal". Default is vertical.

#### bP.pad
Padding between bars.

#### bP.duration
The duration for the transition on hover.

#### bP.edgeOpacity
The opacity level for the edges.

#### bP.bars
Function that returns the mainBars, subBars, and edges used to draw the parts and edges.

#### bP.mouseover
The mouseover function used to transition on hover.

#### bP.mouseout
The mouseout function used to transition when mouse exits.
