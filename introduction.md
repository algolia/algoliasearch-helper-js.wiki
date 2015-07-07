# Introduction to the AlgoliaSearch Helper

The algoliasearch-helper, or helper, is a tool used made to help building
complex search experience.

## Why use the helper

### What is a search UI, anyway?

Basic elements of a search UI :
 - search box (the main input fields)
 - results

As the content grow, filtering with only natural language query might not be as
straightforward as just choosing a category.

Advanced features :
 - facets filters (choosing a date / category)
 - numeric filters (price range, min value...)

### What happens in the UI during a search?

 - User starts typing : fills the searchbox with vacuum
 - Filters brands : chooses Hoover and Tornado
 - Filters by type of product : chooses vaccuum cleaner bag
 - There are several several brands : goes to page 2

When the user clicks on the pager to go to the second page, the search query needs
to contains the page (2) and also all the previous parameters : the content of 
the search box (hoover) and the category filtering (vacuum cleaner bag).

Modeling the data can be tricky.
Storing the data and making it available for the next step of the search requires
some design.
Many components, orchestration of them?
Disjunctive facetting : requires to coordinate the queries.

The Helper solves that!

### How does the helper solves that?

SCHEMA!!!

Decouples search action from the actual answer handling

Models the data : the search is described as well as the parameters in objects

## How does it work?

### Configuration of the helper ?

- Init 

Initialize an algoliasearch client. 
Initialize the helper 

```javascript
var client = algoliasearch( <app_id>, <key> );
var helper = algoliasearchHelper( client, <index> );
```

- answers ?

events

### Search

The actual search is trigger by the `search` method on the helper. The helper takes the
current state of the search and use it to build the query to algolia.

### Refine the search

#### The query

setQuery

#### The managed parameters

Parameters that are not actually sent directly to Algolia, but are transformed

The managed way provide a higher level API wich makes it easy to use.

Only the tags provide a raw API too. This kind of API is on the roadmap for 2.2

#### Parameters settings with methods

List of parameters with methods ( compat or managed )

Others parameters can be set with setQueryParameter


