## 1: Why?

This document describes code which is used to directly interact with d3js (used for the graph visualization in this app). Specifically, prefab functions for groups object groups, in addition to a force simulation starter. The state itself, which these functions give, is kept and used in [d3state.js](https://github.com/crunchypi/wikinodes-app/wiki/d3state.js).

----
## 3: Index.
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
Configure graph links (/edges/relationships) between nodes in the d3js graph. Accepts a config object where:
```
{
  svg         : string, // ID for the group.
  containerID : object, // container svg. See svg(config) 
  oldLinkGroup: object, // what this func returns. Used for appending old+new (so updating).
  edges       : array,  // link data. objects with form {source:num,target:num}, where nums must be valid node IDs (see nodeGroup func)
  linkWidth   : number, // thickness of edges.
  linkColor   : str,    // string specifying edge color in hex ('#FF00FF', for instance). 
}
```

<br><br>

#### function nodeGroup(config)
<br><br>

#### function apply(config)