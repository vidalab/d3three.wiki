Welcome to the d3three wiki!

# Configuration #

Syntax:

```
chart.config({hash})
```

For example:

```javascript
var scatterChart = new D3THREE.Scatter(scatter);
scatterChart.config({color: 0xff00ff});
scatter.render(scatterChart, threeData);
```

## Scatter Plot Options ##

```
color: color of scatter point
pointRadius: size of scatter point

{
  color: 0x4682B4,
  pointRadius: 5
}
```

## Surface Plot Options ##

```
color: color of surface
pointColor: color of hover point
pointRadius: size of hover point

{
  color: 0x4682B4,
  pointColor: 0xff7f0e,
  pointRadius: 2
}
```

# Create Scatter Plot #

[Live demo](https://vida.io/documents/Sp2SzNyhgD8JwFbCe)

1. Initialize d3three:

```javascript
var scatter = new D3THREE();
scatter.init('canvas-scatter');
```

2. Create x, y, z scales:

```javascript
var x = d3.time.scale()
          .range([0, config.x]);

var y = d3.scale.ordinal()
          .rangeBands([0, config.y]);

var z = d3.scale.linear()
          .range([0, config.z]);

// set domain
x.domain([min, max]);
y.domain([min, max]);
z.domain([min, max]);
```

3. Create x, y, z axis:

```javascript
var xAxis = D3THREE.createAxis(scatter)
                .scale(x)
                .orient("x")
                .tickFormat(d3.time.format("%m-%d-%y"));
var yAxis = D3THREE.createAxis(scatter)
                .scale(y)
                .orient("y");
var zAxis = D3THREE.createAxis(scatter)
                .scale(z)
                .orient("z");

// render axis
scatter.render(xAxis);
scatter.render(yAxis);
scatter.render(zAxis);
```

4. Create scatter plot:

```javascript
var scatterChart = new D3THREE.Scatter(scatter);
scatter.render(scatterChart, threeData);
```

5. Run animation loop (three.js animation loop):

```javascript
d3three.animate();
```

# Create Surface Plot #

[Live demo](https://vida.io/documents/BJXoQv89L3RkG574p)

1. Initialize d3three:

```javascript
var surface = new D3THREE();
surface.init('canvas-surface');
```

4. Create surface plot:

```javascript
var surfaceChart = new D3THREE.Surface(surface);
surface.render(surfaceChart, threeData);
```

Steps 2, 3, 5 are similar to scatter plot.