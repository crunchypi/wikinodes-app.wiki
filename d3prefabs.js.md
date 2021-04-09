## 1: Why?

This document describes code which is used to directly interact with d3js (used for the graph visualization in this app). Specifically, prefab functions for groups object groups, in addition to a force simulation starter. The state itself, which these functions give, is kept and used in [d3state.js](https://github.com/crunchypi/wikinodes-app/wiki/d3state.js).

----
## 3: Index.
Note, for example of how these are used, see [d3state.js](https://github.com/crunchypi/wikinodes-app/wiki/d3state.js).
- [```function svg(config)```](#function-svgconfig)
- [```function forceSimulation(config)```](#function-forcesimulationconfig)
- [```function linkGroup(config)```](#function-linkgroupconfig)
- [```function nodeGroup(config)```](#function-nodegroupconfig)
- [```function apply(config)```](#function-applyconfig)

----
## 4: Details.

#### function svg(config)
This func is used to create the graph container SVG itself. If defines some generic UI as well (zoom&pan). The parameter is expected to be an object where:
```
{
  divID         : string, // ID for the group.
  resizeCallback: func()  // Task to do after the graph is resized. 
}
```
<br>

#### function forceSimulation(config)
Configures d3.forceSimulation and accepts a config object where:
```
{
  forceCenterX     : num, // should be width/2 of container.
  forceCenterY     : num, // should be height/2 of container.
  collisionDistance: num, // collision distance between graph nodes.
  linkDistance     : num, // size of edges/links/relationships.
}
```
<br>

#### function linkGroup(config)
Configure and return graph links (/edges/relationships) between nodes in the d3js graph. Accepts a config object where:
```
{
  svg         : string, // container svg. See svg(config)
  containerID : object, // ID for the group.
  oldLinkGroup: object, // what this func returns. Used for appending old+new (so updating).
  edges       : array,  // link data. objects with form {source:num,target:num}, where nums must be valid node IDs (see nodeGroup func)
  linkWidth   : number, // thickness of edges.
  linkColor   : str,    // string specifying edge color in hex ('#FF00FF', for instance). 
}
```

<br>

#### function nodeGroup(config)
Configure and return d3 graph nodes. It creates a composite group consisting of nodes used for data, visual layer & labels. Accepts a config object where:
```
{
  svg          : string,        // container svg. See svg(config)
  containerID  : string,        // ID for the composite group.
  oldNodeGroup : obj,           // what this func returns. Used for appending old+new (so updating).
  nodes        : array,         // node data. See ./graphtypes.js for example.
  nodeSize     : num,           // width of a node.
  nodeColorFunc: func(node),    // func which returns a color string (like '#ff00ff')
  clickEvent   : func(e, node), // callback for when a node is clicked.
  labelOffsetX : num,           // x offset relative to node position.
  labelOffsetY : num,           // y offset relative to node position.
  labelColor   : func(node),    // func which returns a color string (like '#ff00ff')
  linkGroup    : obj            // what is returned by function linkGroup(config)
}
```

<br><br>

#### function apply(config)
Applies d3js force simulation of the groups added in the config object, which is expected to have the following form:
```
{
  nodes           : array, // same as 'nodes' in the config of function nodeGroup(config)
  nodeGroup       : obj,   // what is returned by function nodeGroup(config)
  edges           : array, // same as 'edges' in the config of function linkGroup(config)
  linkGroup       : obj,   // what is returned by function linkGroup(config)
  forceSimulation : obj    // what is returned by function forceSimulation(config)
}
```