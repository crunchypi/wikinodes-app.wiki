## 1: Why?

The app uses a d3js graph in the [Graph.js component](https://github.com/crunchypi/wikinodes-app/wiki/Graph.js), using some configurations described here (background color, for instance).

----
## 4: Details.
Note, all list items below, except the first one, are members of the 'GRAPHCONFIG' object.
- `function clamp(val, min, max)` clamps a value within the specified value.
- `d3containerName` specified a string which is used as grouping ID in d3js.
- `svgBackgroundColor` background color for the graph view/svg.

Configuration group for the size of d3js graph nodes.
- `nodeSizeMin` specifies a minimum value for all nodes in the d3js graph.
- `nodeSizeMax` specifies a maximum value for all nodes in the d3js graph.
- `nodeSizeMultiplier` is used as a node-size multiplier, meant for adjustment through configuration.
- `nodeSize: (nodeCount, containerWidth, containerHeight) => {...}` is used to get actual node size in the d3graph. Defined as a function for dynamic behavior.

Configuration group for the color of d3js graph nodes.
- `nodeColorBrightnessMin` specifies minimum node brighness.
- `nodeColorBrightnessMax` specifies maximum node brighness.
- `nodeColorBrightnessMultiplier` is used as a node brightness multiplier, meant for adjustment through configuration.
- `nodeColor: (n) => {...}` is used to get actual node brighness. Defined as a func for dynamic behavior.

Configuration group for edges/links/relationships between d3js graph nodes
- `linkWidth` specifies width/thickness of edges/links/relationships between nodes.
- `linkColor` specifies color of edges/links/relationships between nodes.
- `linkDistanceMin` Specifies the minimum link size (i.e distance between linked d3js nodes nodes).
- `linkDistanceMax` Specifies the maximum link size (i.e distance between linked d3js nodes nodes).
- `linkDistanceMultiplier` is used to adjust lins sizes (i.e distance between linked d3js nodes nodes), meant for adjustment through configuration.
- `linkDistance: (nodeCount, containerWidth, containerHeight) => {...}` is used to get actual link sizes (i.e distance between linked d3js nodes). Defined as a func for dynamic behavior.

Configuration group for labels attached to d3js graph nodes.
- `labelOffsetX` X position offset relative to nodes.
- `labelOffsetY` Y position offset relative to nodes.
- `labelColor` color of text label.

Configuration for graph behavior.
- `graphNeighbourCount` Specifies the maximum amount of neighbours a node can have in the d3js graph.
- `graphGenerationCount` Specifies how long a node can live in terms of 'generations'. Generations pass by clicking nodes (which traverses the graph because).
