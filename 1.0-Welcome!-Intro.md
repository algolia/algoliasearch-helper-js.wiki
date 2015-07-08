# Introducing the helper

The JS-Helper is the high level library for buildng **non-trivial** search UI.

## What is a search UI anyway?

A search UI is an interface dedicated to search. It provides several key elements :
 - a **query** input box to enter a text based query
 - the filters, or **facets**, to limit the results to a subset of values
 - the **results** which are computed based on the before mentionned elements

You can find those elements in the following screenshot taken from the
[instant search demo](http://demos.algolia.com/instant-search-demo/).

<img src="ui-elements.png" />

The Helper has been created in order to simplify the management of the of search
parameters (the query, and the facets) and to easily keep them in sync with the
results.

## Key characteristics of the Helper

At its core the helper is a stateful object that keeps track of the search parameters
on a single web page. It provides an API to change the values of the search and never
forgets what has been set until the user change the page.

The helper provides an event based interface, so that the code can be organized
much more easily. Currently, the Helper triggers events when the search parameters
are changed, when the results are actually retrieved and when an error happens.

The helper also propose a friendly API to advanced use of Algolia :
 * facetting (conjonctive/AND and disjunctive/OR)
 * numeric filters
 * tags
 * pagination
 * ...

## Getting started with the helper

### Pre-requisites

 * the data are pushed in an Algolia index (INDEX)
 * the credentials to access this index (APP-ID and SEARCH-KEY)
 * a webpage that has already the js client available

### Add the helper dependency

Add the following in your html page : 

`<script src="//cdn.jsdelivr.net/algoliasearch.helper/2/algoliasearch.helper.min.js"></script>`

### Instanciate and configure the helper

```javascript
var client = algoliasearch(APP-ID, SEARCH-KEY)
var helper = algoliasearchHelper(client, INDEX, {
  hitsPerPage : 50
});
```

This creates an helper that will retrieve 50 results per page.

### Handling the results

```javascript
helper.on('result', function(content) {
  console.log(content);
});

helper.on('error', function(err) {
  console.error(err);
});
```

Each time the some results or errors are retrieved, they will be displayed in
the browser console.

### Doing a search

```javascript
helper.setQuery('myQuery').search();
```

This sets the query to the value "myQuery" and then send the search. Then a "result"
event will be sent, which will trigger the previous paragraph handlers. The
console will display the content of the response.

## Going further

 * [The instant search tutorial](https://www.algolia.com/doc/tutorials/instant-search)
 * [The JS-Helper cheat sheet](https://github.com/algolia/algoliasearch-helper-js/blob/master/README.md#helper-cheatsheet)
 * [The reference documentation](http://algolia.github.io/algoliasearch-helper-js/docs/)
 * [The Github repository of the Helper](https://github.com/algolia/algoliasearch-helper-js)
