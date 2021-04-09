## 1: Why?

This app relies on a back-end and this file contains all funcs for doing API calls (mirrors endpoints listed in the README.md at [wikinodes-server]( https://github.com/crunchypi/wikinodes-server)). Here, the back-end IP&port is specified as well.

----
## 3: Index.
- [```async function searchArticlesByID(id)```](#async-function-searcharticlesbyidid)
- [```async function searchArticlesByTitle(title)```](#async-function-searcharticlesbytitletitle)
- [```async function searchArticlesByContent(str, limit=5)```](#async-function-searcharticlesbycontentstr-limit5)
- [```async function searchArticlesByNeighs(id, limit=5)```](#async-function-searcharticlesbyneighsid-limit5)
- [```async function searchHTMLByID(id)```](#async-function-searchhtmlbyidid)
- [```async function checkRelsExist(rels)```](#async-function-checkrelsexistrels)
- [```async function randomArticles(limit)```](#async-function-randomarticleslimit)

----
## 4: Details.

#### async function searchArticlesByID(id)
Searches the backend for an article (partial) with the given id. The ok promise result will be in the following form:
``[{id:1234, title: 'some title'}]``
<br><br>

#### async function searchArticlesByTitle(title)
Searches the backend for one or more article(s) (partial) with the given title. The ok promise result will be in the following form: ``[{id:1234, title:'given title'}, ...]``
<br><br>

#### async function searchArticlesByContent(str, limit=5)
Searches the backend for one or more article(s) (partial) where the body (main text bulk) matches the given str. As this query can result in many nodes, an option (arg) for limiting the response is given. The ok promise result will be in the following form: ``[{id:1234, title:'some title'}, ...]``
<br><br>

#### async function searchArticlesByNeighs(id, limit=5)
Searches the backend for articles that are linked from an article with the specified ID. Limit option limits the response. The ok promise result will be in the following form: ``[{id:1234, title:'some title'}, ...]``
<br><br>

#### async function searchHTMLByID(id)
Searches the backend for the HTML content of an article with the given ID. The ok promise result is a string.
<br><br>

#### async function checkRelsExist(rels)
Checks if relationships between articles (i.e one links another) exist. The expected input is an array of arrays, where the nested one contains two elements: 'from' ID and 'to' ID. For example, if there exists two articles in the database where the former has id 8, latter has id 9, and it is of interest whether or not 8 links to 9, then the function argument can be ``[[8,9]]``  (order matters). If the relationship is true, then the ok promise result will be ``[true]``. This function can naturally have multiple checks, such as ``[[1,2],[3,4],[5,6]] -> (the result might be) [true, true, false]``
<br><br>

#### async function randomArticles(limit)
Retrieves a specified amount of random articles (partial). The ok promise result will be in the following form: ``[{id:1234, title:'some title'}, ...]``
<br><br>
