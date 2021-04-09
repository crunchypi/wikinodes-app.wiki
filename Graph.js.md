## 1: Why?

The app is a visual navigator of Wikipedia and this component contains the d3js graph used for that.

----
## 3: Index.
All of the listed items are methods of **Graph** (react class component)
- [```componentDidMount()```](#componentdidmount)
- [```containerCallbackOnNodeClick = (_, node) => {...}```](#containercallbackonnodeclick--_-node--)
- [```render()```](render)

----
## 4: Details.

#### componentDidMount()
Sets up the d3js graph with [d3state.js](https://github.com/crunchypi/wikinodes-app/wiki/d3state.js) and sets it to this.state. Additionally, this method sets this component as an observer (using [callbackmanager.js](https://github.com/crunchypi/wikinodes-app/wiki/callbackmanager.js)) of the searchbar found in [SearchBar.jsx](https://github.com/crunchypi/wikinodes-app/wiki/SearchBar.jsx). The callback is expected to receive an array of wiki node data (with ids and titles) when the searchbar has been used/completed, and uses that data to reset the aforementioned d3js graph.
<br><br>

#### containerCallbackOnNodeClick = (_, node) => {...}
Is used as a callback that is passed into the [d3state.js](https://github.com/crunchypi/wikinodes-app/wiki/d3state.js) constructor when the graph is set up (in componentDidMount of this class). It registers as a subject (observer pattern, using [callbackmanager.js](https://github.com/crunchypi/wikinodes-app/wiki/callbackmanager.js)), then uses the argument data (node) to fetch relevant HTML from the backend and passes it to all observers
<br><br>

#### render()
Simply returns a div which is hooked to the d3js SVG/Canvas.
<br><br>