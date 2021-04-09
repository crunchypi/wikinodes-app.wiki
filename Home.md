# About.

This is the 'index' page which is mainly used for explaining how the wiki can be used as a reference manual.

## Using this documentation: How do?
On the right is a navigation bar which represents all JS/JSX files as they appear in the filesystem hierarchy (node_modules is naturally excluded, as well as CSS and React boilerplate). Note; all React component files start with a capital letter. The documentation/pages are generally structured like this:

- A brief explanation/reason for why the file was created (context).
- Index of functions/methods.
- Expansion of of the previous point + examples.

## Why?
This repo is part of a larger project (links to other repos are in the README.md file), where the attempt is essentially to create a visual navigator of Wikipedia, using small graphs (backed by data in Neo4j). This code, specifically, is meant to consume data from the [wikinodes-server](https://github.com/crunchypi/wikinodes-server) repo and give users a UI.