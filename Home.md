Welcome to the d3three wiki!

# Create Scatter Plot #

1. Initialize d3three:

    var scatter = new D3THREE();
    scatter.init('canvas-scatter');

2. Create x, y, z scales:

    var x = d3.time.scale()
          .range([0, config.x]);

    var y = d3.scale.ordinal()
          .rangeBands([0, config.y]);

    var z = d3.scale.linear()
          .range([0, config.z]);