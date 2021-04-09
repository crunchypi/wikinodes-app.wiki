## 1: Why?

The code described in this page is written as a glue between all d3js prefabs mentioned in [d3prefabs.js](https://github.com/crunchypi/wikinodes-app/wiki/d3prefabs.js) and the in-memory graph documented in [graphtypes.js](https://github.com/crunchypi/wikinodes-app/wiki/graphtypes.js) -- used from the [Graph.js](https://github.com/crunchypi/wikinodes-app/wiki/Graph.js) React component.

----
## 3: Index.
Note, all the methods below are attached to `class D3State`.
- [```constructor(divID, containerCallbacks)```](#constructordivid-containercallbacks) 
- [```async resetGraph()```](#async-resetgraph)
- [```async resetGraphUsingNode(nodeID, nodeTitle)```](#async-resetgraphusingnodenodeid-nodetitle)
- [```onNodeClick = (e, node) => {...}```](#onnodeclick--e-node--)
- [```setSVG()```](#setsvg)
- [```setForceSimulation()```](#setforcesimulation)
- [```setLinkGroup()```](#setlinkgroup)
- [```setNodeGroup()```](#setnodegroup)
- [```apply()```](#apply)
----
## 4: Details.

#### constructor(divID, containerCallbacks)
Sets up initial state, accepts a divID for the parent div, as well as an object with callbacks.
<br><br>

#### async resetGraph()
Resets the state in this class -- removes everything and adds a new generation of nodes (API call).
<br><br>

#### async resetGraphUsingNode(nodeID, nodeTitle)
Resets the state in this class and replaces it with a new generation, using the specified seed node.
<br><br>

#### onNodeClick = (e, node) => {...}
Callback for when a node is clicked. This is passed to setNodeGroup()
<br><br>

#### setSVG()
Configures and runs [d3prefabs.svg(config)](https://github.com/crunchypi/wikinodes-app/wiki/d3prefabs.js/#function-svgconfig), then sets the result to self.
<br><br>

#### setForceSimulation()
Configures and runs [d3prefabs.forceSimulation(config)](https://github.com/crunchypi/wikinodes-app/wiki/d3prefabs.js/#function-forcesimulationconfig), then sets the result to self.
<br><br>

#### setLinkGroup()
Configures and runs [d3prefabs.linkGroup(config)](https://github.com/crunchypi/wikinodes-app/wiki/d3prefabs.js/#function-linkgroupconfig), then sets the result to self.
<br><br>

#### setNodeGroup()
Configures and runs [d3prefabs.nodeGroup(config)](https://github.com/crunchypi/wikinodes-app/wiki/d3prefabs.js/#function-nodegroupconfig), then sets the result to self.
<br><br>

#### apply()
Uses the d3js prefabs and data in self to run the force simulation, using [d3prefabs.apply(config)](https://github.com/crunchypi/wikinodes-app/wiki/d3prefabs.js/#function-applyconfig)
<br><br>
