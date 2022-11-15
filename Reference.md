
The `AlgoliaSearchHelper` is the main interface of the Helper library. It lets you set the parameters for the search and retrieve information during the search cycle with events:

 - `change`: when a parameter is set or updated
 - `search`: when the search is sent to Algolia
 - `result`: when the results are retrieved from Algolia
 - `error`: when Algolia sends back an error
 - `searchQueueEmpty`: when there is no more pending searches
 - `searchForFacetValues`: when a search is sent to Algolia using `searchForFacetValues`
 - `searchOnce`: when a search is sent to Algolia using `searchOnce`

You can also read the current parameters of the search using the AlgoliaSearchHelper but it might not be the one you expect according to the last results received.

# Instantiate

## algoliasearchHelper

`algoliasearchHelper ( clientindexopts ) ⇒ AlgoliaSearchHelper`

The `algoliasearchHelper` module is the function that will let its contains everything needed to use and instantiate the Algoliasearch Helper. To use the Helper, you also need the [Algolia JS client v3+](https://www.algolia.com/doc/api-client/getting-started/install/javascript/?client=javascript).

### Parameters

Parameter | Type | Description
-|-|-
`client`|`AlgoliaSearch`|An AlgoliaSearch client
`index`|`string`|The name of the index to query
`opts`|[`SearchParameters`](#searchparameters)|An object defining the initial config of the search. It doesn't have to be a `SearchParameters` object, just an object containing the properties you need from it.

### Returns

`AlgoliaSearchHelper`

### Examples

```js
// Using the UMD build
var client = algoliasearch('latency', '6be0576ff61c053d5f9a3225e2a90f76');
var helper = algoliasearchHelper(client, 'bestbuy', {
  facets: ['shipping'],
  disjunctiveFacets: ['category']
});
helper.on('result', function(event) {
  console.log(event.results);
});
helper
  .toggleFacetRefinement('category', 'Movies & TV Shows')
  .toggleFacetRefinement('shipping', 'Free shipping')
  .search();
// The helper is an event emitter using the node API
helper.on('result', updateTheResults);
helper.once('result', updateTheResults);
helper.removeListener('result', updateTheResults);
helper.removeAllListeners('result');
```

# Search

Like the client, the sole purpose of the helper is to make
search query to Algolia.

There are two ways to generate a query to Algolia, using:

 - [`search`](#search-1), triggers the events and all its parameters come directly from the internal search parameters inside the Helper. Most searches will be done using this method because it implements a mechanism that ensure that the answers process will never be outdated. For example, if you do two searches close one to another and if the network is not reliable, you might end up having the second search results before the first one. This can't happen with the event-based method, that's why it is preferred.
 - [`searchOnce`](#searchonce), is to be used for one-shot searches that won't influence the rest of the app. It lets you change the parameters before sending the query.

You can also search facet values with [`searchForFacetValues`](#searchforfacetvalues). This
method can be called in the same way that `searchOnce`.

You can determine if there is an ongoing search with [`hasPendingRequests`](#haspendingrequests) or by listening to the [`searchQueueEmpty`](#searchqueueempty) event.

## search

`search ( ) ⇒ AlgoliaSearchHelper`

![chainable](images/buttons/chainable.svg) ![event:search](images/buttons/event_search.svg) ![event:result](images/buttons/event_result.svg) ![event:error](images/buttons/event_error.svg)

Start the search with the parameters set in the state. When the method is called, it triggers a search event. The results will be available through the result event. If an error occurs, an error will be fired instead.

## searchOnce

`searchOnce ( optionscallback ) ⇒ promiseundefined`

Start a search using a modified version of the current state. This method does not trigger the helper lifecycle and does not modify the state kept internally by the helper. This second aspect means that the next search call will be the same as a search call before calling searchOnce.

### Parameters

Parameter | Type | Description
-|-|-
`options`|`object`|Can contain all the parameters that can be snet to [`SearchParameters`](#searchparameters)| plus the index
`callback`|`function`|Optional callback executed when the response from the server is received.

### Returns

- **`undefined`** - if a `callback` is passed, the method returns `undefined`
- **`promise`** -  if a `callback` isn't passed, the method returns a promise containing an object with two keys:

    - Content with [`SearchResults`](#searchresults)
    - The state used for the query (as `SearchParameters`)

### Examples

```js
// Changing the number of records returned per page to 1
// This example uses the callback API
var state = helper.searchOnce({hitsPerPage: 1},
  function(error, content, state) {
    // if an error occurred it will be passed in error, otherwise its value is null
    // content contains the results formatted as a SearchResults
    // state is the instance of SearchParameters used for this search

// Changing the number of records returned per page to 1
// This example uses the promise API
var state1 = helper.searchOnce({hitsPerPage: 1})
                .then(promiseHandler);

function promiseHandler(res) {
  // res contains
  // {
  //   content : SearchResults
  //   state   : SearchParameters (the one used for this specific search)
  // }
}
```

## searchForFacetValues

`searchForFacetValues ( facetquerymaxFacetHitsuserState ) ⇒ promise.<FacetSearchResult>`

Search for facet values is based on an query and the name of a faceted attribute. This triggers a search and will return a promise. On top of using the query, it also sends the parameters from the state so that the search is narrowed down to only the possible values.

### Parameters

Parameter | Type | Description
-|-|-
`facet`|`string`|The name of the faceted attribute
`query`|`string`|The string query for the search
`maxFacetHits`|`number`|The maximum number values returned. Should be > 0 and <= 100
`userState`|`object`|The set of custom parameters to use on top of the current state. Setting a property to `undefined` removes it in the generated query.

### Returns

`promise.<FacetSearchResult>` - the results of the search.

### See also

[FacetSearchResult](#facetsearchresult)

## hasPendingRequests

`hasPendingRequests ( ) ⇒ boolean`

This method returns `true` if there is currently at least one on-going search.

## clearCache

`clearCache ( ) ⇒ AlgoliaSearchHelper`

Clears the cache of the underlying Algolia client.

### Returns

`boolean` - `true` if there is a search pending.

### Returns

`AlgoliaSearchHelper`

# Derive/multiple queries

## Derive

`derive ( fn ) ⇒ DerivedHelper`

Creates an derived instance of the Helper. A derived helper is a way to request other indices synchronised with the lifecycle of the main Helper. This mechanism uses the multiqueries feature of Algolia to aggregate all the requests in a single network call.

This method takes a function that is used to create a new [`SearchParameters`](#searchparameters)| that will be used to create requests to Algolia. Those new requests are created just before the search event. The signature of the function is SearchParameters -> SearchParameters.

This method returns a new DerivedHelper which is an EventEmitter that fires the same search, result and error events. Those events, however, will receive data specific to this DerivedHelper and the SearchParameters that is returned by the call of the parameter function.

### Parameter

Parameter | Type | Description
-|-|-
`fn`|`function`| SearchParameters -> SearchParameters

### Returns

`DerivedHelper`	

# Query and index

## Set query

`setQuery ( q ) ⇒ AlgoliaSearchHelper`

![chainable](images/buttons/chainable.svg) ![event:change](images/buttons/event_change.svg)

Sets the text query used for the search.

### Parameter

Parameter | Type | Description
-|-|-
`q`|`string`|The user query

## setIndex

`setIndex ( name ) ⇒ AlgoliaSearchHelper`

![chainable](images/buttons/chainable.svg) ![event:change](images/buttons/event_change.svg)

Updates the name of the index that will be targeted by the query.

### Parameter

Parameter | Type | Description
-|-|-
`name`|`string`|The index name

## getIndex

`getIndex ( ) ⇒ string`

Gets the name of the currently used index.

### Returns

`string`

### Example

```js
helper.setIndex('highestPrice_products').getIndex();
// returns 'highestPrice_products
```

# Pagination

## setPage

`setPage ( page ) ⇒ AlgoliaSearchHelper`

![chainable](images/buttons/chainable.svg) ![event:change](images/buttons/event_change.svg)

Updates the current page.

### Parameter

Parameter | Type | Description
-|-|-
`page`|`number`|The page number

## nextPage

`nextPage ( ) ⇒ AlgoliaSearchHelper`

![chainable](images/buttons/chainable.svg) ![event:change](images/buttons/event_change.svg)

Increments the page number by one.

### Example

```js
helper.setPage(0).nextPage().getPage();
// returns 1
```

## previousPage

`previousPage ( ) ⇒ AlgoliaSearchHelper`

![chainable](images/buttons/chainable.svg) ![event:change](images/buttons/event_change.svg)

Decrements the page number by one.

### Example

```js
helper.setPage(1).previousPage().getPage();
// returns 0
```

## getPage

`getPage ( ) ⇒ number`

Get the currently selected page.

### Returns

`number` - the current page.

# Query parameters

Set any Algolia query parameter. 

## setQueryParameter

`setQueryParameter ( parametervalue ) ⇒ AlgoliaSearchHelper`

![chainable](images/buttons/chainable.svg) ![event:change](images/buttons/event_change.svg)

See the full list of parameters in the [REST API documentation](https://www.algolia.com/doc/rest-api/search/).The most commonly used parameters have their own shortcuts or benefit from higher-level APIs (such as filters and facets).

### Parameters

Parameter | Type | Description
-|-|-
`parameter`|`string`|Name of the parameter to update
`value`|Any|New value of the parameter

### Example

```js
helper.setQueryParameter('hitsPerPage', 20).search()
```

# Conjunctive facets

Conjunctive facets are used to filter values from a facetted
attribute. The filters set on an attribute are combined using
an `and`, hence the conjunctive adjective.

If we have a dataset of movies, and we have an array of genre for
each movie, we can then do the following:

```js
// Helper is already configured
helper.addFacetRefinement('film-genre', 'comedy');
helper.addFacetRefinement('film-genre', 'science-fiction');

// The filters are:
// film-genre = comedy AND film-genre = science-fiction
```

## Configuration

The conjunctive facets that will be used in the implementation
need to be declared at the initialization of the helper, this
way:

```js
var helper = AlgoliasearchHelper(client, indexName, {
  facets: ['nameOfTheAttribute']
});
```

The values that can be used for filtering are retrieved with
the answer from Algolia. They are accessible using the
[getFacetValues](#getFacetValues) methods on the
[SearchResults](#SearchResults) object.

## Methods

### clearRefinements

`clearRefinements ( name ) ⇒ AlgoliaSearchHelper`

![chainable](images/buttons/chainable.svg) ![event:change](images/buttons/event_change.svg)

Remove all the types of refinements except tags. A string can be provided to remove only the refinements of a specific attribute. For more advanced use case, you can provide a function instead. This function should follow the [clearCallback](#clearcallback) definition.

#### Parameter

Parameter | Type | Description
-|-|-
`name`|`string`|Optional name of the facet or attribute on which we want to remove all refinements

#### Examples

```js
// Removing all the refinements
helper.clearRefinements().search();
// Removing all the filters on a the category attribute.
helper.clearRefinements('category').search();
// Removing only the exclude filters on the category facet.
helper.clearRefinements(function(value, attribute, type) {
  return type === 'exclude' && attribute === 'category';
}).search();
```
### addFacetRefinement

`addFacetRefinement ( facetvalue ) ⇒ AlgoliaSearchHelper`

![chainable](images/buttons/chainable.svg) ![event:change](images/buttons/event_change.svg)

Adds a filter to a faceted attribute with the `value` provided. If the filter is already set, it doesn't change the filters.

#### Parameters

Parameter | Type | Description
-|-|-
`facet`|`string`|The facet to refine
`value`|`string`|The associated value (will be converted to string)

### removeFacetRefinement

`removeFacetRefinement ( facetvalue ) ⇒ AlgoliaSearchHelper`

![chainable](images/buttons/chainable.svg) ![event:change](images/buttons/event_change.svg)

Removes a filter to a faceted attribute with the `value` provided. If the filter is not set, it doesn't change the filters.

If the value is omitted, then this method will remove all the filters for the attribute.

#### Parameters

Parameter | Type | Description
-|-|-
`facet`|`string`|The facet to refine
`value`|`string`|The associated value

### toggleFacetRefinement

`toggleFacetRefinement ( facetvalue ) ⇒ AlgoliaSearchHelper`

![chainable](images/buttons/chainable.svg) ![event:change](images/buttons/event_change.svg)

Adds or removes a filter to a faceted attribute with the value provided. If the value is set then it removes it, otherwise it adds the filter.

This method can be used for conjunctive, disjunctive and hierarchical filters.

#### Parameters

Parameter | Type | Description
-|-|-
`facet`|`string`|The facet to refine
`value`|`string`|The associated value

### hasRefinements

`hasRefinements ( attribute ) ⇒ boolean`

Check if an attribute has any numeric, conjunctive, disjunctive or hierarchical filters.

#### Parameter

Parameter | Type | Description
-|-|-
`attribute`|`string`|The name of the attribute

#### Returns

`boolean`- `true` if the attribute is filtered by at least one value

#### Examples

```js
// hasRefinements works with numeric, conjunctive, disjunctive and hierarchical filters
helper.hasRefinements('price'); // false
helper.addNumericRefinement('price', '>', 100);
helper.hasRefinements('price'); // true

helper.hasRefinements('color'); // false
helper.addFacetRefinement('color', 'blue');
helper.hasRefinements('color'); // true

helper.hasRefinements('material'); // false
helper.addDisjunctiveFacetRefinement('material', 'plastic');
helper.hasRefinements('material'); // true

helper.hasRefinements('categories'); // false
helper.toggleFacetRefinement('categories', 'kitchen > knife');
helper.hasRefinements('categories'); // tru
```

### getRefinements

`getRefinements ( facetName ) ⇒ (FacetRefinement|NumericRefinement)[]`

Get the list of refinements for a given attribute. This method works with conjunctive, disjunctive, excluding and numerical filters.

#### Parameter

Parameter | Type | Description
-|-|-
`facetName`|`string`|Attribute name used for faceting

#### Returns

`(FacetRefinement|NumericRefinement)[]`. All refinements are objects that contain a value and a type. Numeric also contains an operator.

#### Examples

```js
helper.addNumericRefinement('price', '>', 100);
helper.getRefinements('price');
// [
//   {
//     "value": [
//       100
//     ],
//     "operator": ">",
//     "type": "numeric"
//   }
// ]
helper.addFacetRefinement('color', 'blue');
helper.addFacetExclusion('color', 'red');
helper.getRefinements('color');
// [
//   {
//     "value": "blue",
//     "type": "conjunctive"
//   },
//   {
//     "value": "red",
//     "type": "exclude"
//   }
// ]
helper.addDisjunctiveFacetRefinement('material', 'plastic');
// [
//   {
//     "value": "plastic",
//     "type": "disjunctive"
//   }
// ]
```

# Disjunctive facets

Disjunctive facets are used to filter values from a facetted
attribute. The filters set on an attribute are combined using
an `or`, hence the disjunctive adjective.

If we have a dataset of TV's, and we have an attribute that
defines the kind of tech used, we can then do the following:

```js
// Helper is already configured
helper.addDisjunctiveFacetRefinement('tech', 'crt');
helper.addDisjunctiveFacetRefinement('tech', 'led');
helper.addDisjunctiveFacetRefinement('tech', 'plasma');

// The filters are:
// tech = crt OR tech = led OR tech = plasma
```

## Configuration

The disjunctive facets that will be used in the implementation
need to be declared at the initialization of the helper, this
way:

```js
var helper = AlgoliasearchHelper(client, indexName, {
  disjunctiveFacets: ['nameOfTheAttribute']
});
```

The values that can be used for filtering are retrieved with
the answer from Algolia. They are accessible using the
[getFacetValues](#getFacetValues) methods on the
[SearchResults](#SearchResults) object.

## Methods

### addDisjunctiveFacetRefinement

`addDisjunctiveFacetRefinement ( facetvalue ) ⇒ AlgoliaSearchHelper`

![chainable](images/buttons/chainable.svg) ![event:change](images/buttons/event_change.svg)

Adds a disjunctive filter to a faceted attribute with the value provided. If the filter is already set, it doesn't change the filters.

#### Parameters

Parameter | Type | Description
-|-|-
`facet`|`string`|The facet to refine
`value`|`string`|The associated value (will be converted to string)

### removeDisjunctiveFacetRefinement

`removeDisjunctiveFacetRefinement ( facetvalue ) ⇒ AlgoliaSearchHelper`

![chainable](images/buttons/chainable.svg) ![event:change](images/buttons/event_change.svg)

Removes a disjunctive filter to a faceted attribute with the value provided. If the filter is not set, it doesn't change the filters.

If the value is omitted, then this method will remove all the filters for the attribute.

#### Parameters

Parameter | Type | Description
-|-|-
`facet`|`string`|The facet to refine
`value`|`string`|The associated value

### [clearRefinements](#clearrefinements)

### [hasRefinements](#hasrefinements)

# Hierarchical facets

Hierarchical facets are useful to build hierarchical navigation menus, such as:

```
| products
  > fruits
    > citrus
    | strawberries
    | peaches
    | apples
```

## Usage

To build a hierarchical menu, use hierarchical faceting:

```js
var helper = algoliasearchHelper(client, indexName, {
  hierarchicalFacets: [{
    name: 'products',
    attributes: ['categories.lvl0', 'categories.lvl1']
  }]
});
```

If your objects look like this:

```json
{
  "objectID": "123",
  "name": "orange",
  "categories": {
    "lvl0": "fruits",
    "lvl1": "fruits > citrus"
  }
}
```

And you refine `products` like this:

```js
helper.toggleFacetRefinement('products', 'fruits > citrus');
```

You will get a hierarchical navigation menu of your facet values.

```js
helper.on('result', function(event){
  console.log(event.results.hierarchicalFacets[0]);
  // {
  //   'name': 'products',
  //   'count': null,
  //   'isRefined': true,
  //   'path': null,
  //   'data': [{
  //     'name': 'fruits',
  //     'path': 'fruits',
  //     'count': 1,
  //     'isRefined': true,
  //     'data': [{
  //       'name': 'citrus',
  //       'path': 'fruits > citrus',
  //       'count': 1,
  //       'isRefined': true,
  //       'data': null
  //     }]
  //   }]
  // }
});
```

To ease navigation, the engine:

- Provides root level categories
- Provides the current refinement sub-categories (`fruits > citrus > *`: n + 1)
- Provides the parent refinement (`fruits > citrus` => `fruits`: n -1) categories
- Refines the search using the current hierarchical refinement

## Multiple values per level

Your records can also share multiple categories between one another by using arrays inside your object:

```json
{
  "objectID": "123",
  "name": "orange",
  "categories": {
    "lvl0": ["fruits", "color"],
    "lvl1": ["fruits > citrus", "color > orange"]
  }
},
{
  "objectID": "456",
  "name": "grapefruit",
  "categories": {
    "lvl0": ["fruits", "color", "new"],
    "lvl1": ["fruits > citrus", "color > yellow", "new > citrus"]
  }
}
```

## Specifying another separator

```js
var helper = algoliasearchHelper(client, indexName, {
  hierarchicalFacets: [{
    name: 'products',
    attributes: ['categories.lvl0', 'categories.lvl1'],
    separator: '|'
  }]
});

helper.toggleFacetRefinement('products', 'fruits|citrus');
```

Would mean that your objects look like so:

```json
{
  "objectID": "123",
  "name": "orange",
  "categories": {
    "lvl0": "fruits",
    "lvl1": "fruits|citrus"
  }
}
```

## Specifying a different sort order for values

The default sort for the hierarchical facet view is: `isRefined:desc (first show refined), name:asc (then sort by name)`.

You can specify a different sort order by using:

```js
var helper = algoliasearchHelper(client, indexName, {
  hierarchicalFacets: [{
    name: 'products',
    attributes: ['categories.lvl0', 'categories.lvl1'],
    sortBy: ['count:desc', 'name:asc'] // first show the most common values, then sort by name
  }]
});
```

The available sort tokens are:

- count
- isRefined
- name
- path

## Restrict results and hierarchical values to non-root level

If you have a lot of levels But you only want to get the values starting at "citrus", you can use `rootPath`

```
- fruits
  - yellow
    - citrus
      - spicy
```

Specify `rootPath` to filter the hierarchical values:

```js
var helper = algoliasearchHelper(client, indexName, {
  hierarchicalFacets: [{
    name: 'products',
    attributes: ['categories.lvl0', 'categories.lvl1', 'categories.lvl2', 'categories.lvl3'],
    rootPath: 'fruits > yellow > citrus'
  }]
});
```

Setting a rootPath will refine the results on it **automatically**.

## Hide parent level of current parent level

By default the hierarchical facet returns the child and parent facet values of the current refinement.

If you don't want to get the parent facet values, set `showParentLevel` to `false`:

```js
var helper = algoliasearchHelper(client, indexName, {
  hierarchicalFacets: [{
    name: 'products',
    attributes: ['categories.lvl0', 'categories.lvl1'],
    showParentLevel: false
  }]
});
```

## Methods

### addHierarchicalFacetRefinement

`addHierarchicalFacetRefinement ( facetpath ) ⇒ AlgoliaSearchHelper`

![chainable](images/buttons/chainable.svg) ![event:change](images/buttons/event_change.svg)

Adds a refinement on a hierarchical facet. It will throw an exception if the facet is not defined or if the facet is already refined.

#### Parameters

Parameter | Type | Description
-|-|-
`facet`|`string`|The facet name
`path`|`string`|The hierarchical facet path

### getHierarchicalFacetBreadcrumb

`getHierarchicalFacetBreadcrumb ( facetName ) ⇒ array.<string>`

Get the current breadcrumb for a hierarchical facet, as an array

#### Parameter

Parameter | Type | Description
-|-|-
`facetName`|`string`|Hierarchical facet name

#### Returns

`array.<string>` - the path as an array of strings.

### removeHierarchicalFacetRefinement

`removeHierarchicalFacetRefinement ( facet ) ⇒ AlgoliaSearchHelper`

![chainable](images/buttons/chainable.svg) ![event:change](images/buttons/event_change.svg)

Removes the refinement set on a hierarchical facet.

#### Parameter

Parameter | Type | Description
-|-|-
`facet`|`string`|The facet name

### [toggleFacetRefinement](#togglefacetrefinement)

# Facet exclusions

The facet exclusions are not a type of facets by themselves,
they are conjunctive facets. The following set of methods let
you specify wich value not to keep in the results. See the
[conjunctive facets](#conjunctive-facets) for more information
on how to configure them.

## addFacetExclusion

`addFacetExclusion ( facetvalue ) ⇒ AlgoliaSearchHelper`

![chainable](images/buttons/chainable.svg) ![event:change](images/buttons/event_change.svg)

Adds a an exclusion filter to a faceted attribute with the value provided. If the filter is already set, it doesn't change the filters.

### Parameters

Parameter | Type | Description
-|-|-
`facet`|`string`|The facet to refine
`value`|`string`|The associated value (will be converted to string)

## removeFacetExclusion

`removeFacetExclusion ( facetvalue ) ⇒ AlgoliaSearchHelper`

![chainable](images/buttons/chainable.svg) ![event:change](images/buttons/event_change.svg)

Removes an exclusion filter to a faceted attribute with the value provided. If the filter is not set, it doesn't change the filters.

If the value is omitted, then this method will remove all the filters for the attribute.

### Parameters

Parameter | Type | Description
-|-|-
`facet`|`string`|The facet to refine
`value`|`string`|The associated value

## toggleFacetExclusion

`toggleFacetExclusion ( facetvalue ) ⇒ AlgoliaSearchHelper`

![chainable](images/buttons/chainable.svg) ![event:change](images/buttons/event_change.svg)

Adds or removes an exclusion filter to a faceted attribute with the value provided. If the value is set then it removes it, otherwise it adds the filter.

### Parameters

Parameter | Type | Description
-|-|-
`facet`|`string`|The facet to refine
`value`|`string`|The associated value

## isExcluded

`isExcluded ( facetvalue ) ⇒ boolean`

Check if a value is excluded for a specific faceted attribute. If the value is omitted then the function checks if there is any excluding refinements.

### Parameters

Parameter | Type | Description
-|-|-
`facet`|`string`|Name of the attribute for used for faceting
`value`|`string`|Optional value. If passed will test that this value is filtering the given facet.

### Returns

`boolean` - 'true` if refined

### Examples

```js
helper.isExcludeRefined('color'); // false
helper.isExcludeRefined('color', 'blue') // false
helper.isExcludeRefined('color', 'red') // false

helper.addFacetExclusion('color', 'red');

helper.isExcludeRefined('color'); // true
helper.isExcludeRefined('color', 'blue') // false
helper.isExcludeRefined('color', 'red') // true
```

## [hasRefinements](#hasrefinements)

# Numeric filters

The numeric filters don't require any configuration. However
they require that the attribute is stored as a number in
Algolia.

## addNumericRefinement

`addNumericRefinement ( attributeoperatorvalue ) ⇒ AlgoliaSearchHelper`

![chainable](images/buttons/chainable.svg) ![event:change](images/buttons/event_change.svg)

Adds a an numeric filter to an attribute with the operator and value provided. If the filter is already set, it doesn't change the filters.

### Parameters

Parameter | Type | Description
-|-|-
`attribute`|`string`|The attribute on which the numeric filter applies
`operator`|`string`|The operator of the filter
`value`|`number`|The value of the filter

## removeNumericRefinement

`removeNumericRefinement ( attributeoperatorvalue ) ⇒ AlgoliaSearchHelper`

![chainable](images/buttons/chainable.svg) ![event:change](images/buttons/event_change.svg)

Removes an numeric filter to an attribute with the operator and value provided. If the filter is not set, it doesn't change the filters.

Some parameters are optional, triggering different behavior:

- If the value isn't provided, then all the numeric value will be removed for the specified attribute/operator couple.
- If the operator isn't provided either, then all the numeric filter on this attribute will be removed.

### Parameters

Parameter | Type | Description
-|-|-
`attribute`|`string`|The attribute on which the numeric filter applies
`operator`|`string`|The operator of the filter
`value`|`number`|The value of the filter

## getNumericRefinement

`getNumericRefinement ( attributeoperator ) ⇒ (number|number[])[]`

Return the current refinement for the (attribute, operator)

### Parameters

Parameter | Type | Description
-|-|-
`attribute`|`string`|Attribute in the record
`operator`|`string`|Operator applied on the refined values

### Returns

`(number|number[])[]` - refined values.

# Tag filters

The tag filters don't require any configuration. However,
they require to be stored in the `_tags` attribute in
Algolia.

## clearTags

`clearTags ( ) ⇒ AlgoliaSearchHelper`

![chainable](images/buttons/chainable.svg) ![event:change](images/buttons/event_change.svg)

Remove all the tag filters.

## addTag

`addTag ( tag ) ⇒ AlgoliaSearchHelper`

![chainable](images/buttons/chainable.svg) ![event:change](images/buttons/event_change.svg)

Adds a tag filter with the tag provided. If the filter is already set, it doesn't change the filters.

### Parameter

Parameter | Type | Description
-|-|-
`tag`|`string`|The tag to add to the filter

## removeTag

`removeTag ( tag ) ⇒ AlgoliaSearchHelper`

![chainable](images/buttons/chainable.svg) ![event:change](images/buttons/event_change.svg)

Removes a tag filter with the tag provided. If the filter is not set, it doesn't change the filters.

### Parameter

Parameter | Type | Description
-|-|-
`tag`|`string`|Tag to remove from the filter

## toggleTag

`toggleTag ( tag ) ⇒ AlgoliaSearchHelper`

![chainable](images/buttons/chainable.svg) ![event:change](images/buttons/event_change.svg)

Adds or removes a tag filter with the value provided. If the value is set then it removes it, otherwise it adds the filter.

### Parameter

Parameter | Type | Description
-|-|-
`tag`|`string`|Tag to remove or add

## hasTag

`hasTag ( tag ) ⇒ boolean`

Check if the string is a currently filtering tag.

### Parameter

Parameter | Type | Description
-|-|-
`tag`|`string`|Tag to check

### Returns

`boolean`

## getTags

`getTags ( ) ⇒ string[]`

Get all the tags currently set to filters the results.

### Returns

`string[]` - the list of tags currently set.

# State management

## setState

`setState ( newState ) ⇒ AlgoliaSearchHelper`

![chainable](images/buttons/chainable.svg) ![event:change](images/buttons/event_change.svg)

Set the whole state.

> **Warning**
> Will erase THE previous state.

### Parameter

Parameter | Type | Description
-|-|-
`newState`|[`SearchParameters`](#searchparameters)|The new state

## overrideStateWithoutTriggeringChangeEvent

`overrideStateWithoutTriggeringChangeEvent ( newState ) ⇒ AlgoliaSearchHelper`

![chainable](images/buttons/chainable.svg)

Override the current state without triggering a change event. Do not use this method unless you know what you are doing. (see the example for a legit use case)

### Parameter

Parameter | Type | Description
-|-|-
`newState`|[`SearchParameters`](#searchparameters)|The new state

### Examples

```js
helper.on('change', function(state){
   // In this function you might want to find a way to store the state in the url/history
   updateYourURL(state)
 })
 window.onpopstate = function(event){
   // This is naive though as you should check if the state is really defined etc.
   helper.overrideStateWithoutTriggeringChangeEvent(event.state).search()
```

# Events

{{> jsdoc jsdoc/helper/event:change}}
{{> jsdoc jsdoc/helper/event:search}}
{{> jsdoc jsdoc/helper/event:result}}
{{> jsdoc jsdoc/helper/event:error}}
{{> jsdoc jsdoc/helper/event:searchQueueEmpty}}
{{> jsdoc jsdoc/helper/event:searchOnce}}
{{> jsdoc jsdoc/helper/event:searchForFacetValues}}

# Client management

{{> jsdoc jsdoc/helper/getClient}}
{{> jsdoc jsdoc/helper/setClient}}

# SearchResults

The SearchResults is the interface to read the results received from
Algolia search API. Most of the data is accessible directly through
properties. The exception being the data used for the features that
are implemented on top of Algolia API such as faceting.

## Results

{{> jsdoc jsdoc/results/hits}}

## Facets and filters methods

{{> jsdoc jsdoc/results/getFacetValues}}
{{> jsdoc jsdoc/results/getFacetStats}}
{{> jsdoc jsdoc/results/getRefinements}}

## Geolocation data

{{> jsdoc jsdoc/results/aroundLatLng}}
{{> jsdoc jsdoc/results/automaticRadius}}

## Results metadata

{{> jsdoc jsdoc/results/hitsPerPage}}
{{> jsdoc jsdoc/results/nbHits}}
{{> jsdoc jsdoc/results/nbPages}}

## Parameters

{{> jsdoc jsdoc/results/index}}
{{> jsdoc jsdoc/results/query}}
{{> jsdoc jsdoc/results/page}}
{{> jsdoc jsdoc/results/parsedQuery}}

## Query rules

{{> jsdoc jsdoc/results/userData}}

## Technical metadata

{{> jsdoc jsdoc/results/processingTimeMS}}
{{> jsdoc jsdoc/results/serverUsed}}
{{> jsdoc jsdoc/results/exhaustiveFacetsCount}}
{{> jsdoc jsdoc/results/exhaustiveNbHits}}

# Types

The helper structures the way the data is sent and retrieved
from the Algolia API. Here is the list of those common structure
that you might encounter in the documentation.

{{> jsdoc jsdoc/helper/FacetRefinement}}
{{> jsdoc jsdoc/helper/NumericRefinement}}
{{> jsdoc jsdoc/helper/FacetSearchResult}}
{{> jsdoc jsdoc/helper/FacetSearchHit}}
{{> jsdoc jsdoc/results/Facet}}
{{> jsdoc jsdoc/results/FacetValue}}
{{> jsdoc jsdoc/results/HierarchicalFacet}}
{{> jsdoc jsdoc/results/Refinement}}
{{> jsdoc jsdoc/state/clearCallback}}
{{> jsdoc jsdoc/state/FacetList}}
{{> jsdoc jsdoc/state/OperatorList}}

# SearchParameters

The SearchParameters is the class that structures all the parameters
that are needed to build a query to Algolia.

The SearchParameters instances are usually referred to as the state of
the search. This state is available when receiving `change` and `search`
events, and with `result` as a secondary parameter. Alternatively,
it can be retrieved using `helper.state`.

SearchParameter is an immutable class. Each setter method returns a new
instance with the modification, and does not modify the object it is
called on.

# Attributes

The SearchParameters stores all the parameters to make the queries to Algolia.
They can be of two types:

 - Raw parameters. Those parameters are sent directly to Algolia
without any transformation. Like the query or any configuration that
you can find in the [REST API documentation](https://www.algolia.com/doc/rest-api/search/).
 - Managed parameters. Those parameters are structured inside the
SearchParameters in a way that makes them easy to use with a programmatic
API. But those are not native to Algolia.

