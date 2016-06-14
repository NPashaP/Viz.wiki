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
        .data([['x','A',5],['x'.'B',6]])
        .fill(function(d){ return {'x':'red','y':'blue'}[d.primary];))

The fill function will be passed an object ```{primary:,secondary:,...}``` to return a color for it.

#### bP.keyPrimary
Function for the primary part.

#### bP.keySecondary
Function for the secondary part.

#### bP.Value
Function for the metric.

#### bP.width
The width of the chart.

#### bP.height
The height of the chart

#### bP.barSize
The size of the bars.

#### bP.min
The min height/width of each bar.

#### bP.orient
The orientation of the chart.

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
