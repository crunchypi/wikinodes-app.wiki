## 1: Why?

There are two main components in this app; graph (with nodes representing Wikipedia articles) and a view which is filled with the content of Wikipedia articles. This page covers the component defined for the latter. 

----
## 3: Index.
The method(s) below are of `class WikiBox extends Component`.
- [```componentDidMount()```](#componentdidmount)
- [```render()```](#render)

----
## 4: Details.

#### componentDidMount()
Registers itself as an observer, using the code described in the [callbackmanager.js](https://github.com/crunchypi/wikinodes-app/wiki/callbackmanager.js) page, of the 'containerCallbackOnNodeClick' method attached to the 'Graph' component (details: [Graph.js](https://github.com/crunchypi/wikinodes-app/wiki/Graph.js)). The callback accepts a string which is intended to be HTML that is retrieved from the API after clicking on a node in the graph. This string is set to this.state.content.
<br><br>

#### render()
Returns a div with an element which uses the HTML string set in this.state.content (see componentDidMount()).
<br><br>