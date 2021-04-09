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
#### formatD3Nodes()
#### formatD3Edges()
#### preservedNodeChan()
#### trimGeneration(force=false)
#### async recalculateEdges()
#### async addInitialGenerationBySeedNode(seedNode, pullNeigh=true)
#### async addInitialGeneration(nodeID=undefined, nodeTitle=undefined, pullNeigh=true)