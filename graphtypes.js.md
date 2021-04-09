## 1: Why?

One of the main features of this app is to display a graph with nodes representing Wikipedia articles, and the code described on this page keeps the primary state of that graph (as opposed to the secondary state, used with d3js for visualization), which is utilized by [d3state.js](https://github.com/crunchypi/wikinodes-app/wiki/d3state.js). 

<br>

There are three types here: Node, Edge & Graph. Here are a few general details:
```
// # This file contains code for managing graph data, which
// # is intended to be used internally by d3js state (found
// # inside this folder).

// # The purpose of Node(s) is to be used inside Graph and
// # contain values which are provided by the api -- also
// # additional state that is set and used by d3js.

// # The graph data-structure inside Graph is a bit special;
// # it stores nodes inside a hashmap, where keys are id's
// # and values are Node(s) with those id's (id's are given
// # by the api and server db, so should be unique). Edge(s),
// # on the other hand, are stored inside an array and contain
// # id's (from&to) of Nodes, which are used to access the
// # aforementioned hashmap.
```



----
## 3: Index.
The only type in this src with methods is `class Graph`, they are:
- [```constructor()```](#constructor)
- [```formatD3Nodes()```](#formatd3nodes)
- [```formatD3Edges()```](#formatd3edges)
- [```preservedNodeChan()```](#preservednodechan)
- [```trimGeneration(force=false)```](#trimgenerationforcefalse)
- [```async recalculateEdges()```](#async-recalculateedges)
- [```async addInitialGenerationBySeedNode(seedNode, pullNeigh=true)```](#async-addinitialgenerationbyseednodeseednode-pullneightrue)
- [```async addInitialGeneration(nodeID=undefined, nodeTitle=undefined, pullNeigh=true)```](#async-addinitialgenerationnodeidundefined-nodetitleundefined-pullneightrue)

----
## 4: Details.

#### constructor()
Sets up state in self.
<br>><br>

#### formatD3Nodes()
Returns all nodes contained in this instance in a format that works for D3JS.
<br>><br>

#### formatD3Edges()
Returns all edges contained in this instance in a format that works for D3JS.
<br>><br>

#### preservedNodeChan()
Get all special nodes (marked as preserved) contained in this instance -- in an array that is ordered by their generations (ascending order).
<br>><br>

#### trimGeneration(force=false)
Removes all expired data, specifically Nodes that have exceeded the specified <GRAPHCONFIG.graphGenerationCount> and all associated edges. This also ticks the generation count in each Node. Toggling <force> to true will also removed all preserved Nodes.
<br>><br>

#### async recalculateEdges()
Re-calculates all edges by checking with the api. As such, this method can be very expensive.
<br>><br>

#### async addInitialGenerationBySeedNode(seedNode, pullNeigh=true)
This method evolves this Graph instance. It uses a seed, which is expected to be a Node (or undefined for random). The seed will be added to this graph, along with any neighbours (disabled with <pullNeigh>=false) which are found by the api. This method also recalculates all edges at the end (and ticks generations).
<br>><br>

#### async addInitialGeneration(nodeID=undefined, nodeTitle=undefined, pullNeigh=true)
Like `async addInitialGenerationBySeedNode(seedNode, pullNeigh=true)` but where only the ID and title of a seed node is known.
<br>><br>
