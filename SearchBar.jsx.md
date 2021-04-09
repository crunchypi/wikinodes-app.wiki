## 1: Why?

The component described here is created such that users can directly search the back-end for content. It is hooked up to the component defined in [Graph.js](https://github.com/crunchypi/wikinodes-app/wiki/Graph.js) (so searches can update the on-screen graph) through the observer pattern described in the [callbackmanager.js](https://github.com/crunchypi/wikinodes-app/wiki/callbackmanager.js) page.

----
## 3: Index.
Note, the methods listed below are of `class SearchBar extends Component`
- [```done = () => {...}```](#done----)
- [```textInput = () => {...}```](#textinput----)
- [```render()```](#render)

----
## 4: Details.

#### done = () => {...}
The purpose of this component is to capture user input in a text field and this method is called when that input is completed (enter key or other means). When called, it the method registers itself as a subject (observer pattern) using code in [callbackmanager.js](https://github.com/crunchypi/wikinodes-app/wiki/callbackmanager.js), makes an API call (for content lookup, using text input in this.state) and passes the response to all observers.
<br><br>

#### textInput = () => {...}
Returns a div with the search bar.
<br><br>

#### render()
Returns a div containing the element returned by this.textInput()