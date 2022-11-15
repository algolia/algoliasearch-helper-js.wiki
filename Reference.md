# AlgoliaSearchHelper

The `AlgoliaSearchHelper` is the main interface of the Helper library. It lets you set the parameters for the search and retrieve information during the search cycle with [events](#events).vYou can also read the current parameters of the search using the AlgoliaSearchHelper but it might not be the one you expect according to the last results received.

## Instantiate

### algoliasearchHelper

`algoliasearchHelper ( clientindexopts ) ⇒ AlgoliaSearchHelper`

The `algoliasearchHelper` module is the function that will let its contains everything needed to use and instantiate the Algoliasearch Helper. To use the Helper, you also need the [Algolia JS client v3+](https://www.algolia.com/doc/api-client/getting-started/install/javascript/?client=javascript).

#### Parameters

Parameter | Type | Description
-|-|-
`client`|`AlgoliaSearch`|An AlgoliaSearch client
`index`|`string`|The name of the index to query
`opts`|[`SearchParameters`](#searchparameters)|An object defining the initial config of the search. It doesn't have to be a `SearchParameters` object, just an object containing the properties you need from it.

#### Returns

`AlgoliaSearchHelper`

#### Examples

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

## Search

Like the client, the sole purpose of the helper is to make
search query to Algolia.

There are two ways to generate a query to Algolia, using:

 - [`search`](#search-1), triggers the events and all its parameters come directly from the internal search parameters inside the Helper. Most searches will be done using this method because it implements a mechanism that ensure that the answers process will never be outdated. For example, if you do two searches close one to another and if the network is not reliable, you might end up having the second search results before the first one. This can't happen with the event-based method, that's why it is preferred.
 - [`searchOnce`](#searchonce), is to be used for one-shot searches that won't influence the rest of the app. It lets you change the parameters before sending the query.

You can also search facet values with [`searchForFacetValues`](#searchforfacetvalues). This
method can be called in the same way that `searchOnce`.

You can determine if there is an ongoing search with [`hasPendingRequests`](#haspendingrequests) or by listening to the [`searchQueueEmpty`](#searchqueueempty) event.

### search

`search ( ) ⇒ AlgoliaSearchHelper`

![chainable](images/buttons/chainable.svg) [![event:search](images/buttons/event_search.svg)](#eventsearch) [![event:result](images/buttons/event_result.svg)](#eventresult) [![event:error](images/buttons/event_error.svg)](#eventerror)

Start the search with the parameters set in the state. When the method is called, it triggers a search event. The results will be available through the result event. If an error occurs, an error will be fired instead.

### searchOnce

`searchOnce ( optionscallback ) ⇒ promiseundefined`

Start a search using a modified version of the current state. This method does not trigger the helper lifecycle and does not modify the state kept internally by the helper. This second aspect means that the next search call will be the same as a search call before calling searchOnce.

#### Parameters

Parameter | Type | Description
-|-|-
`options`|`object`|Can contain all the parameters that can be snet to [`SearchParameters`](#searchparameters)| plus the index
`callback`|`function`|Optional callback executed when the response from the server is received.

#### Returns

- **`undefined`** - if a `callback` is passed, the method returns `undefined`
- **`promise`** -  if a `callback` isn't passed, the method returns a promise containing an object with two keys:

    - Content with [`SearchResults`](#searchresults)
    - The state used for the query (as `SearchParameters`)

#### Examples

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

### searchForFacetValues

`searchForFacetValues ( facetquerymaxFacetHitsuserState ) ⇒ promise.<FacetSearchResult>`

Search for facet values is based on an query and the name of a faceted attribute. This triggers a search and will return a promise. On top of using the query, it also sends the parameters from the state so that the search is narrowed down to only the possible values.

#### Parameters

Parameter | Type | Description
-|-|-
`facet`|`string`|The name of the faceted attribute
`query`|`string`|The string query for the search
`maxFacetHits`|`number`|The maximum number values returned. Should be > 0 and <= 100
`userState`|`object`|The set of custom parameters to use on top of the current state. Setting a property to `undefined` removes it in the generated query.

#### Returns

`promise.<FacetSearchResult>` - the results of the search.

#### See also

[FacetSearchResult](#facetsearchresult)

### hasPendingRequests

`hasPendingRequests ( ) ⇒ boolean`

This method returns `true` if there is currently at least one on-going search.

### clearCache

`clearCache ( ) ⇒ AlgoliaSearchHelper`

Clears the cache of the underlying Algolia client.

#### Returns

`boolean` - `true` if there is a search pending.

#### Returns

`AlgoliaSearchHelper`

## Derive/multiple queries

### Derive

`derive ( fn ) ⇒ DerivedHelper`

Creates an derived instance of the Helper. A derived helper is a way to request other indices synchronised with the lifecycle of the main Helper. This mechanism uses the multiqueries feature of Algolia to aggregate all the requests in a single network call.

This method takes a function that is used to create a new [`SearchParameters`](#searchparameters)| that will be used to create requests to Algolia. Those new requests are created just before the search event. The signature of the function is SearchParameters -> SearchParameters.

This method returns a new DerivedHelper which is an EventEmitter that fires the same search, result and error events. Those events, however, will receive data specific to this DerivedHelper and the SearchParameters that is returned by the call of the parameter function.

#### Parameter

Parameter | Type | Description
-|-|-
`fn`|`function`| SearchParameters -> SearchParameters

#### Returns

`DerivedHelper`	

## Query and index

### Set query

`setQuery ( q ) ⇒ AlgoliaSearchHelper`

![chainable](images/buttons/chainable.svg) [![event:change](images/buttons/event_change.svg)](#eventchange)
Sets the text query used for the search.

#### Parameter

Parameter | Type | Description
-|-|-
`q`|`string`|The user query

### setIndex

`setIndex ( name ) ⇒ AlgoliaSearchHelper`

![chainable](images/buttons/chainable.svg) [![event:change](images/buttons/event_change.svg)](#eventchange)

Updates the name of the index that will be targeted by the query.

#### Parameter

Parameter | Type | Description
-|-|-
`name`|`string`|The index name

### getIndex

`getIndex ( ) ⇒ string`

Gets the name of the currently used index.

#### Returns

`string`

#### Example

```js
helper.setIndex('highestPrice_products').getIndex();
// returns 'highestPrice_products
```

## Pagination

### setPage

`setPage ( page ) ⇒ AlgoliaSearchHelper`

![chainable](images/buttons/chainable.svg) [![event:change](images/buttons/event_change.svg)](#eventchange)

Updates the current page.

#### Parameter

Parameter | Type | Description
-|-|-
`page`|`number`|The page number

### nextPage

`nextPage ( ) ⇒ AlgoliaSearchHelper`

![chainable](images/buttons/chainable.svg) [![event:change](images/buttons/event_change.svg)](#eventchange)

Increments the page number by one.

#### Example

```js
helper.setPage(0).nextPage().getPage();
// returns 1
```

### previousPage

`previousPage ( ) ⇒ AlgoliaSearchHelper`

![chainable](images/buttons/chainable.svg) [![event:change](images/buttons/event_change.svg)](#eventchange)

Decrements the page number by one.

#### Example

```js
helper.setPage(1).previousPage().getPage();
// returns 0
```

### getPage

`getPage ( ) ⇒ number`

Get the currently selected page.

#### Returns

`number` - the current page.

## Query parameters

Set any Algolia query parameter. 

### setQueryParameter

`setQueryParameter ( parametervalue ) ⇒ AlgoliaSearchHelper`

![chainable](images/buttons/chainable.svg) [![event:change](images/buttons/event_change.svg)](#eventchange)

See the full list of parameters in the [REST API documentation](https://www.algolia.com/doc/rest-api/search/).The most commonly used parameters have their own shortcuts or benefit from higher-level APIs (such as filters and facets).

#### Parameters

Parameter | Type | Description
-|-|-
`parameter`|`string`|Name of the parameter to update
`value`|Any|New value of the parameter

#### Example

```js
helper.setQueryParameter('hitsPerPage', 20).search()
```

## Conjunctive facets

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

### Configuration

The conjunctive facets that will be used in the implementation
need to be declared at the initialization of the helper, this
way:

```js
var helper = AlgoliasearchHelper(client, indexName, {
  facets: ['nameOfTheAttribute']
});
```

The values that can be used for filtering are retrieved with the answer from Algolia. They are accessible using the [getFacetValues](#getFacetValues) methods on the [SearchResults](#SearchResults) object.

### Methods

#### clearRefinements

`clearRefinements ( name ) ⇒ AlgoliaSearchHelper`

![chainable](images/buttons/chainable.svg) [![event:change](images/buttons/event_change.svg)](#eventchange)

Remove all the types of refinements except tags. A string can be provided to remove only the refinements of a specific attribute. For more advanced use case, you can provide a function instead. This function should follow the [clearCallback](#clearcallback) definition.

##### Parameter

Parameter | Type | Description
-|-|-
`name`|`string`|Optional name of the facet or attribute on which we want to remove all refinements

##### Examples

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
#### addFacetRefinement

`addFacetRefinement ( facetvalue ) ⇒ AlgoliaSearchHelper`

![chainable](images/buttons/chainable.svg) [![event:change](images/buttons/event_change.svg)](#eventchange)

Adds a filter to a faceted attribute with the `value` provided. If the filter is already set, it doesn't change the filters.

##### Parameters

Parameter | Type | Description
-|-|-
`facet`|`string`|The facet to refine
`value`|`string`|The associated value (will be converted to string)

#### removeFacetRefinement

`removeFacetRefinement ( facetvalue ) ⇒ AlgoliaSearchHelper`

![chainable](images/buttons/chainable.svg) [![event:change](images/buttons/event_change.svg)](#eventchange)

Removes a filter to a faceted attribute with the `value` provided. If the filter is not set, it doesn't change the filters.

If the value is omitted, then this method will remove all the filters for the attribute.

##### Parameters

Parameter | Type | Description
-|-|-
`facet`|`string`|The facet to refine
`value`|`string`|The associated value

#### toggleFacetRefinement

`toggleFacetRefinement ( facetvalue ) ⇒ AlgoliaSearchHelper`

![chainable](images/buttons/chainable.svg) [![event:change](images/buttons/event_change.svg)](#eventchange)

Adds or removes a filter to a faceted attribute with the value provided. If the value is set then it removes it, otherwise it adds the filter.

This method can be used for conjunctive, disjunctive and hierarchical filters.

##### Parameters

Parameter | Type | Description
-|-|-
`facet`|`string`|The facet to refine
`value`|`string`|The associated value

#### hasRefinements

`hasRefinements ( attribute ) ⇒ boolean`

Check if an attribute has any numeric, conjunctive, disjunctive or hierarchical filters.

##### Parameter

Parameter | Type | Description
-|-|-
`attribute`|`string`|The name of the attribute

##### Returns

`boolean`- `true` if the attribute is filtered by at least one value

##### Examples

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

#### getRefinements

`getRefinements ( facetName ) ⇒ (FacetRefinement|NumericRefinement)[]`

Get the list of refinements for a given attribute. This method works with conjunctive, disjunctive, excluding and numerical filters.

##### Parameter

Parameter | Type | Description
-|-|-
`facetName`|`string`|Attribute name used for faceting

##### Returns

`(FacetRefinement|NumericRefinement)[]`. All refinements are objects that contain a value and a type. Numeric also contains an operator.

##### Examples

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

## Disjunctive facets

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

### Configuration

The disjunctive facets that will be used in the implementation
need to be declared at the initialization of the helper, this
way:

```js
var helper = AlgoliasearchHelper(client, indexName, {
  disjunctiveFacets: ['nameOfTheAttribute']
});
```

The values that can be used for filtering are retrieved with the answer from Algolia. They are accessible using the [getFacetValues](#getFacetValues) methods on the [SearchResults](#SearchResults) object.

### Methods

#### addDisjunctiveFacetRefinement

`addDisjunctiveFacetRefinement ( facetvalue ) ⇒ AlgoliaSearchHelper`

![chainable](images/buttons/chainable.svg) [![event:change](images/buttons/event_change.svg)](#eventchange)

Adds a disjunctive filter to a faceted attribute with the value provided. If the filter is already set, it doesn't change the filters.

##### Parameters

Parameter | Type | Description
-|-|-
`facet`|`string`|The facet to refine
`value`|`string`|The associated value (will be converted to string)

#### removeDisjunctiveFacetRefinement

`removeDisjunctiveFacetRefinement ( facetvalue ) ⇒ AlgoliaSearchHelper`

![chainable](images/buttons/chainable.svg) [![event:change](images/buttons/event_change.svg)](#eventchange)

Removes a disjunctive filter to a faceted attribute with the value provided. If the filter is not set, it doesn't change the filters.

If the value is omitted, then this method will remove all the filters for the attribute.

##### Parameters

Parameter | Type | Description
-|-|-
`facet`|`string`|The facet to refine
`value`|`string`|The associated value

#### [clearRefinements](#clearrefinements)

#### [hasRefinements](#hasrefinements)

## Hierarchical facets

Hierarchical facets are useful to build hierarchical navigation menus, such as:

```
| products
  > fruits
    > citrus
    | strawberries
    | peaches
    | apples
```

### Usage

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

### Multiple values per level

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

### Specifying another separator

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

### Specifying a different sort order for values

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

### Restrict results and hierarchical values to non-root level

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

### Hide parent level of current parent level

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

### Methods

#### addHierarchicalFacetRefinement

`addHierarchicalFacetRefinement ( facetpath ) ⇒ AlgoliaSearchHelper`

![chainable](images/buttons/chainable.svg) [![event:change](images/buttons/event_change.svg)](#eventchange)

Adds a refinement on a hierarchical facet. It will throw an exception if the facet is not defined or if the facet is already refined.

##### Parameters

Parameter | Type | Description
-|-|-
`facet`|`string`|The facet name
`path`|`string`|The hierarchical facet path

#### getHierarchicalFacetBreadcrumb

`getHierarchicalFacetBreadcrumb ( facetName ) ⇒ array.<string>`

Get the current breadcrumb for a hierarchical facet, as an array

##### Parameter

Parameter | Type | Description
-|-|-
`facetName`|`string`|Hierarchical facet name

##### Returns

`array.<string>` - the path as an array of strings.

#### removeHierarchicalFacetRefinement

`removeHierarchicalFacetRefinement ( facet ) ⇒ AlgoliaSearchHelper`

![chainable](images/buttons/chainable.svg) [![event:change](images/buttons/event_change.svg)](#eventchange)

Removes the refinement set on a hierarchical facet.

##### Parameter

Parameter | Type | Description
-|-|-
`facet`|`string`|The facet name

#### [toggleFacetRefinement](#togglefacetrefinement)

## Facet exclusions

The facet exclusions are not a type of facets by themselves,
they are conjunctive facets. The following set of methods let
you specify wich value not to keep in the results. See the
[conjunctive facets](#conjunctive-facets) for more information
on how to configure them.

### addFacetExclusion

`addFacetExclusion ( facetvalue ) ⇒ AlgoliaSearchHelper`

![chainable](images/buttons/chainable.svg) [![event:change](images/buttons/event_change.svg)](#eventchange)

Adds a an exclusion filter to a faceted attribute with the value provided. If the filter is already set, it doesn't change the filters.

#### Parameters

Parameter | Type | Description
-|-|-
`facet`|`string`|The facet to refine
`value`|`string`|The associated value (will be converted to string)

### removeFacetExclusion

`removeFacetExclusion ( facetvalue ) ⇒ AlgoliaSearchHelper`

![chainable](images/buttons/chainable.svg) [![event:change](images/buttons/event_change.svg)](#eventchange)

Removes an exclusion filter to a faceted attribute with the value provided. If the filter is not set, it doesn't change the filters.

If the value is omitted, then this method will remove all the filters for the attribute.

#### Parameters

Parameter | Type | Description
-|-|-
`facet`|`string`|The facet to refine
`value`|`string`|The associated value

### toggleFacetExclusion

`toggleFacetExclusion ( facetvalue ) ⇒ AlgoliaSearchHelper`

![chainable](images/buttons/chainable.svg) [![event:change](images/buttons/event_change.svg)](#eventchange)

Adds or removes an exclusion filter to a faceted attribute with the value provided. If the value is set then it removes it, otherwise it adds the filter.

#### Parameters

Parameter | Type | Description
-|-|-
`facet`|`string`|The facet to refine
`value`|`string`|The associated value

### isExcluded

`isExcluded ( facetvalue ) ⇒ boolean`

Check if a value is excluded for a specific faceted attribute. If the value is omitted then the function checks if there is any excluding refinements.

#### Parameters

Parameter | Type | Description
-|-|-
`facet`|`string`|Name of the attribute for used for faceting
`value`|`string`|Optional value. If passed will test that this value is filtering the given facet.

#### Returns

`boolean` - 'true` if refined

#### Examples

```js
helper.isExcludeRefined('color'); // false
helper.isExcludeRefined('color', 'blue') // false
helper.isExcludeRefined('color', 'red') // false

helper.addFacetExclusion('color', 'red');

helper.isExcludeRefined('color'); // true
helper.isExcludeRefined('color', 'blue') // false
helper.isExcludeRefined('color', 'red') // true
```

### [hasRefinements](#hasrefinements)

## Numeric filters

The numeric filters don't require any configuration. However
they require that the attribute is stored as a number in
Algolia.

### addNumericRefinement

`addNumericRefinement ( attributeoperatorvalue ) ⇒ AlgoliaSearchHelper`

![chainable](images/buttons/chainable.svg) [![event:change](images/buttons/event_change.svg)](#eventchange)

Adds a an numeric filter to an attribute with the operator and value provided. If the filter is already set, it doesn't change the filters.

#### Parameters

Parameter | Type | Description
-|-|-
`attribute`|`string`|The attribute on which the numeric filter applies
`operator`|`string`|The operator of the filter
`value`|`number`|The value of the filter

### removeNumericRefinement

`removeNumericRefinement ( attributeoperatorvalue ) ⇒ AlgoliaSearchHelper`

![chainable](images/buttons/chainable.svg) [![event:change](images/buttons/event_change.svg)](#eventchange)

Removes an numeric filter to an attribute with the operator and value provided. If the filter is not set, it doesn't change the filters.

Some parameters are optional, triggering different behavior:

- If the value isn't provided, then all the numeric value will be removed for the specified attribute/operator couple.
- If the operator isn't provided either, then all the numeric filter on this attribute will be removed.

#### Parameters

Parameter | Type | Description
-|-|-
`attribute`|`string`|The attribute on which the numeric filter applies
`operator`|`string`|The operator of the filter
`value`|`number`|The value of the filter

### getNumericRefinement

`getNumericRefinement ( attributeoperator ) ⇒ (number|number[])[]`

Return the current refinement for the (attribute, operator)

#### Parameters

Parameter | Type | Description
-|-|-
`attribute`|`string`|Attribute in the record
`operator`|`string`|Operator applied on the refined values

#### Returns

`(number|number[])[]` - refined values.

## Tag filters

The tag filters don't require any configuration. However,
they require to be stored in the `_tags` attribute in
Algolia.

### clearTags

`clearTags ( ) ⇒ AlgoliaSearchHelper`

![chainable](images/buttons/chainable.svg) [![event:change](images/buttons/event_change.svg)](#eventchange)

Remove all the tag filters.

### addTag

`addTag ( tag ) ⇒ AlgoliaSearchHelper`

![chainable](images/buttons/chainable.svg) [![event:change](images/buttons/event_change.svg)](#eventchange)

Adds a tag filter with the tag provided. If the filter is already set, it doesn't change the filters.

#### Parameter

Parameter | Type | Description
-|-|-
`tag`|`string`|The tag to add to the filter

### removeTag

`removeTag ( tag ) ⇒ AlgoliaSearchHelper`

![chainable](images/buttons/chainable.svg) [![event:change](images/buttons/event_change.svg)](#eventchange)

Removes a tag filter with the tag provided. If the filter is not set, it doesn't change the filters.

#### Parameter

Parameter | Type | Description
-|-|-
`tag`|`string`|Tag to remove from the filter

### toggleTag

`toggleTag ( tag ) ⇒ AlgoliaSearchHelper`

![chainable](images/buttons/chainable.svg) [![event:change](images/buttons/event_change.svg)](#eventchange)

Adds or removes a tag filter with the value provided. If the value is set then it removes it, otherwise it adds the filter.

#### Parameter

Parameter | Type | Description
-|-|-
`tag`|`string`|Tag to remove or add

### hasTag

`hasTag ( tag ) ⇒ boolean`

Check if the string is a currently filtering tag.

#### Parameter

Parameter | Type | Description
-|-|-
`tag`|`string`|Tag to check

#### Returns

`boolean`

### getTags

`getTags ( ) ⇒ string[]`

Get all the tags currently set to filters the results.

#### Returns

`string[]` - the list of tags currently set.

## State management

### setState

`setState ( newState ) ⇒ AlgoliaSearchHelper`

![chainable](images/buttons/chainable.svg) [![event:change](images/buttons/event_change.svg)](#eventchange)

Set the whole state.

> **Warning.** Will erase the previous state.

#### Parameter

Parameter | Type | Description
-|-|-
`newState`|[`SearchParameters`](#searchparameters)|The new state

### overrideStateWithoutTriggeringChangeEvent

`overrideStateWithoutTriggeringChangeEvent ( newState ) ⇒ AlgoliaSearchHelper`

![chainable](images/buttons/chainable.svg)

Override the current state without triggering a change event. Do not use this method unless you know what you are doing (see the example)

#### Parameter

Parameter | Type | Description
-|-|-
`newState`|[`SearchParameters`](#searchparameters)|The new state

#### Examples

```js
helper.on('change', function(state){
   // In this function you might want to find a way to store the state in the url/history
   updateYourURL(state)
 })
 window.onpopstate = function(event){
   // This is naive though as you should check if the state is really defined etc.
   helper.overrideStateWithoutTriggeringChangeEvent(event.state).search()
```

## Events

The `AlgoliaSearchHelper` helps retrieve information during the search cycle with events:

 - [`change`](#eventchange): when a parameter is set or updated
 - [`search`](#eventsearch): when the search is sent to Algolia
 - [`result`](#eventresult): when the results are retrieved from Algolia
 - [`error`](#eventerror): when Algolia sends back an error
 - [`searchQueueEmpty`](#eventsearchqueueempty): when there is no more pending searches
 - [`searchForFacetValues`](#eventsearchforfacetvalues): when a search is sent to Algolia using `searchForFacetValues`
 - [`searchOnce`](#eventsearchonce): when a search is sent to Algolia using `searchOnce`

### event:change

Event triggered when a parameter is set or updated.

#### Parameters

Parameter | Type | Description
-|-|-
`event.state`|`SearchParameters`](#searchparameters)|The current parameters with the latest changes applied
`event.results`|[`SearchResults`](#searchresults)|The previous results received from Algolia. `null` if it's the first search

#### Examples

```js
helper.on('change', function(event) {
  console.log('The parameters have changed');
});
```

### event:search

Event triggered when a main search is sent to Algolia.

#### Parameters

Parameter | Type | Description
-|-|-
`event.state`|`SearchParameters`](#searchparameters)|The parameters used for this search
`event.results`|[`SearchResults`](#searchresults)|The previous results received from Algolia. `null` if it's the first search

#### Example

```js
helper.on('search', function(event) {
  console.log('Search sent');
});
```

### event:result

Event triggered when the results are retrieved from Algolia.

#### Parameters

Parameter | Type | Description
-|-|-
`event.state`|`SearchParameters`](#searchparameters)|The parameters used to query Algolia. Those might be different from the one in the helper instance (for example, if the network is unreliable)
`event.results`|[`SearchResults`](#searchresults)|The results received from Algolia

#### Example

```js
helper.on('result', function(event) {
  console.log('Search results received');
});
```

### event:error

Event triggered when Algolia sends back an error. For example, if an unknown parameter is used, the error can be caught using this event.

#### Parameter

Parameter | Type | Description
-|-|-	
`event.error`|`Error`|The error returned by the Algolia.

#### Example

```js
helper.on('error', function(event) {
  console.log('Houston we got a problem.');
});
```

### event:searchQueueEmpty

Event triggered when the queue of queries have been depleted (with any result or outdated queries).

#### Example

```js
helper.on('searchQueueEmpty', function() {
  console.log('No more search pending');
  // This is received before the result event if we're not expecting new results
});

helper.search();
```

### event:searchOnce

Event triggered when a search using `searchOnce` is sent to Algolia.

#### Parameter

Parameter | Type | Description
-|-|-
`event.state`|`SearchParameters`](#searchparameters)|The parameters used for this search if it's the first search

#### Example

```js
helper.on('searchOnce', function(event) {
  console.log('searchOnce sent');
});
```

### event:searchForFacetValues

Event triggered when a search using `searchForFacetValues` is sent to Algolia.

#### Parameters

Parameter | Type | Description
-|-|-
`event.state`|`SearchParameters`](#searchparameters)|The parameters used for this search if it's the first search
`event.facet`|`string`|The facet being searched
`event.query`|`string`|The query used to search the facet

#### Example

```js
helper.on('searchForFacetValues', function(event) {
  console.log('searchForFacetValues sent');
});
```

## Client management

### getClient

`getClient ( ) ⇒ AlgoliaSearch`

Gets the instance of the currently used client.

#### Returns

`AlgoliaSearch`

### setClient

`setClient ( newClient ) ⇒ AlgoliaSearchHelper`

Updates the internal client instance. If the reference of the clients are equal then no update is done.

#### Parameter

Parameter | Type | Description
-|-|-
`newClient`|`AlgoliaSearch`|An `AlgoliaSearch` client

#### Returns

`AlgoliaSearchHelper`

# SearchResults

`SearchResults` reads the results received from Algolia's search API. Most of the data is accessible directly through properties. The exception being the data used for the features that are implemented on top of Algolia API such as faceting.

## Results

### hits

`hits - object[]`

All the records that match the search parameters. Each record is augmented with a new attribute `_highlightResult` which is an object keyed by attribute and with the following properties:

- `value`: the value of the facet highlighted (HTML)
- `matchLevel`: full, partial or none depending on how the query terms match

## Facets and filters methods

### getFacetValues

`getFacetValues ( attributeopts ) ⇒ FacetValue[]HierarchicalFacetundefined`

Get a the list of values for a given facet attribute. Those values are sorted refinement first, descending count (bigger value on top), and name ascending (alphabetical order). The sort formula can overridden using either string based predicates or a function.

This method will return all the values returned by the Algolia engine plus all the values already refined. This means that it can happen that the maxValuesPerFacet configuration might not be respected if you have facet values that are already refined.

#### Parameter

Parameter | Type | Description
-|-|-
`attribute`|`string`|Attribute name
`opts`|`object`|Configuration options.
`opts.facetOrdering`|`boolean`|Force the use of facetOrdering from the result if a sortBy is present. If sortBy isn't present, facetOrdering will be used automatically.
`opts.sortBy`|`string[]function`|When using strings, it consists of the name of the FacetValue or the HierarchicalFacet attributes with the order (`asc` or `desc`). For example, to order the value by count, the argument would be `['count:asc']`. If only the attribute name is specified, the ordering defaults to the one specified in the default value for this attribute. When not specified, the order is `asc`. This parameter can also be a function which takes two facet values and should return a number, 0 if equal, 1 if the first argument is bigger or -1 otherwise. The default value for this attribute `['isRefined:desc', 'count:desc', 'name:asc']`

#### Returns

`FacetValue[]` or `HierarchicalFacet`, or `undefined`, depending on the type of facet of the attribute requested (hierarchical, disjunctive or conjunctive)

#### Examples

```js
helper.on('result', function(event){
  //get values ordered only by name ascending using the string predicate
  event.results.getFacetValues('city', {sortBy: ['name:asc']});
  //get values  ordered only by count ascending using a function
  event.results.getFacetValues('city', {
    // this is equivalent to ['count:asc']
    sortBy: function(a, b) {
      if (a.count === b.count) return 0;
      if (a.count > b.count)   return 1;
      if (b.count > a.count)   return -1;
    }
  });
});
```

### getFacetStats

`getFacetStats ( attribute ) ⇒ object`

Returns the facet stats if attribute is defined and the facet contains some. Otherwise returns `undefined`.

#### Parameter

Parameter | Type | Description
-|-|-
`attribute`|`string`|Name of the faceted attribute

#### Returns

`object` - the facet's stats

### getRefinements

`getRefinements ( ) ⇒ Refinement[]`

Returns all refinements for all filters + tags. It also provides additional information: count and exhaustiveness for each filter.

See the [refinement type](#refinement) for an exhaustive view of the available data.

For a numeric refinement, results are grouped per operator, this means that it will return responses for operators which are empty.

#### Returns

`Refinement[]` - all the refinements.

## Geolocation data

### aroundLatLng

`aroundLatLng - string`

The position guessed by IP address.

### automaticRadius

`automaticRadius - string`

The radius computed by Algolia.

## Results metadata

### hitsPerPage

`hitsPerPage - number`

Number of hits per page requested.

### nbHits

`nbHits - number`

Total number of hits of this query on the index.

### nbPages

`nbPages - number`

Total number of pages with respect to the number of hits per page and the total number of hits.

## Parameters

### index

`index - string`

Index where the results come from.

### query

`query - string`

Query used to generate the results.

### page

`page - number`

The current page.

### parsedQuery

`parsedQuery - string`

The query as parsed by the engine given all the [query rules](#query-rules).

## Query rules

### userData

`userData - object[]`

Contains the userData if they are set by a query rule.

## Technical metadata

### processingTimeMS

`processingTimeMS - number`

Sum of the processing time of all the queries.

### serverUsed

`serverUsed - string`

String identifying the server used to serve this request.

getRankingInfo needs to be set to `true` for this to be returned

### exhaustiveFacetsCount

`exhaustiveFacetsCount - boolean` 

`true' if the counts of the facets is exhaustive.

### exhaustiveNbHits

`exhaustiveNbHits - boolean`

`true' if the number of hits is exhaustive.

# Types

The helper structures the way the data is sent and retrieved
from the Algolia API. Here is the list of those common structure
that you might encounter in the documentation.

## FacetRefinement

`FacetRefinement - record-like object`

### Properties

Property | Type | Description
-|-|-
`value`|`string`|The string used to filter the attribute
`type`|`string`|The type of filter: 'conjunctive', 'disjunctive', 'exclude'

## NumericRefinement

`NumericRefinement - record-like object`

### Properties

Property | Type | Description
-|-|-
`value`|`number[]`|The numbers that are used for filtering this attribute with the specified operator.
`operator`|`string`|The faceting data: value, number of entries
`type`|`string`|Will be 'numeric'

## FacetSearchResult

`FacetSearchResult - record-like object`

Structure of the data resolved by the [`searchForFacetValues()`](#searchforfacetvalues) promise.

### Properties

Property | Type | Description
-|-|-
`facetHits`|[`FacetSearchHit`](#facetsearchhit)|The results for this search for facet values
`processingTimeMS`|`number`|Time taken by the query inside the engine

## FacetSearchHit

`FacetSearchHit - record-like object`

Structure of each result when using [`searchForFacetValues()`](#searchforfacetvalues).

### Properties

Property | Type | Description
-|-|-
`value`|`string`|The facet value
`highlighted`|`string`|The facet value highlighted with the query string
`count`|`number`|Number of occurrence of this facet value
`isRefined`|`boolean`|`true` if the value is already refined

## Facet

`Facet - record-like object`

### Properties

Property | Type | Description
-|-|-
`name`|`string`|The name of the attribute in the record
`data`|`object`|The faceting data: value, number of entries
`stats`|`object`|`undefined` unless facet_stats is retrieved from Algolia

## FacetValue

`FacetValue - record-like object`

### Properties

Property | Type | Description
-|-|-
`name`|`string`|The facet value
`count`|`number`|Number of times this facet appears in the results
`isRefined`|`boolean`|Is the facet currently selected?
`isExcluded`|`boolean`|Is the facet currently excluded (only for conjunctive facets)?

## HierarchicalFacet

`HierarchicalFacet - record-like object`

### Properties

Property | Type | Description
-|-|-
`name`|`string`|Name of the current value given the hierarchical level, trimmed. If root node, you get the facet name
`count`|`number`|The number of objects matching this hierarchical value
`path`|`string`|The current hierarchical value full path
`isRefined`|`boolean`|`true` if the current value was refined, `false` otherwise
`data`|`HierarchicalFacet[]`|Sub-values for the current level

## Refinement

`Refinement - record-like object`

### Properties

Property | Type | Description
-|-|-
`type`|`string`|The type of filter used: numeric, facet, exclude, disjunctive, hierarchical
`attributeName`|`string`|Name of the attribute used for filtering
`name`|`string`|The value of the filter
`numericValue`|`number`|The value as a number. Only for numeric filters.
`operator`|`string`|The operator used. Only for numeric filters.
`count`|`number`|The number of computed hits for this filter. Only on facets.
`exhaustive`|`boolean`|Is the count exhaustive?

## clearCallback

`clearCallback - function`

Callback used for the [`clearRefinements`](#clearrefinements) method.

### Properties

Property | Type | Description
-|-|-
`value`|<code>OperatorList &#124; FacetList</code>|The value of the filter
`key`|`string`|The current attribute name
`type`|`string`|numeric, disjunctiveFacet, conjunctiveFacet, hierarchicalFacet or exclude depending on the type of facet

### Returns

`boolean` - `true` if the element should be removed. `false` otherwise.

## FacetList

`FacetList - string[]`

Stores the list of values used to filter a single attribute.

## OperatorList

`OperatorList - { string: (number|number[])[] }`

Stores numeric filters with the operator as the key. The supported operators are `=`, `>`, `<`, `>=`, `<=`, and `!=`.

# SearchParameters

The `SearchParameters` class structures all the parameters
that are needed to build a query to Algolia.

`SearchParameters` instances are usually referred to as the state of
the search. This state is available when receiving `change` and `search`
events, and with `result` as a secondary parameter. Alternatively,
it can be retrieved using `helper.state`.

`SearchParameters` is an immutable class. Each setter method returns a new
instance with the modification, and doesn't modify the object it is
called on.

## Attributes

`SearchParameters` stores all the parameters to make the queries to Algolia.
They can be of two types:

 - Raw parameters. Those parameters are sent directly to Algolia
without any transformation. Like the query or any configuration that
you can find in the [REST API documentation](https://www.algolia.com/doc/rest-api/search/).
 - Managed parameters. Those parameters are structured inside the
SearchParameters in a way that makes them easy to use with a programmatic
API. But those are not native to Algolia.

All the attributes specific to the helper are described below:

### disjunctiveFacets

`disjunctiveFacets - string[]`

This attribute contains the list of all the disjunctive facets used. This list will be added to requested facets in the facets attribute sent to Algolia.

### disjunctiveFacetsRefinements

`disjunctiveFacetsRefinements - { string: SearchParameters.FacetList }`

This attribute contains all the filters that need to be applied on the disjunctive facets. Each facet must be properly defined in the [`disjunctiveFacets`](#disjunctivefacets) attribute.

The key is the name of the facet, and the `FacetList` contains all filters selected for the associated facet name.

When querying Algolia, the values stored in this attribute will be translated into the `facetFilters` attribute

### facets

`facets - string[]`

This attribute contains the list of all the conjunctive facets used. This list will be added to requested facets in the facets attribute sent to Algolia.

### facetsExcludes

`facetsExcludes - { string: SearchParameters.FacetList }`
\
This attribute contains all the filters that need to be excluded from the conjunctive facets. Each facet must be properly defined in the [`facets`](#facets) attribute.

The key is the name of the facet, and the `FacetList` contains all filters excluded for the associated facet name.

When querying algolia, the values stored in this attribute will be translated into the `facetFilters` attribute.

### facetsRefinements

`facetsRefinements - { string: SearchParameters.FacetList }`

This attribute contains all the filters that need to be applied on the conjunctive facets. Each facet must be properly defined in the [`facets`](#facets) attribute.

The key is the name of the facet, and the `FacetList` contains all filters selected for the associated facet name.

When querying algolia, the values stored in this attribute will be translated into the `facetFilters` attribute.

### hierarchicalFacets

`hierarchicalFacets - string[]object[]`

This attribute contains the list of all the hierarchical facets used. This list will be added to requested facets in the facets attribute sent to algolia. Hierarchical facets are a sub type of disjunctive facets that let you filter faceted attributes hierarchically
 
### hierarchicalFacetsRefinements

`hierarchicalFacetsRefinements - { string: SearchParameters.FacetList }`

This attribute contains all the filters that need to be applied on the hierarchical facets. Each facet must be properly defined in the [`hierarchicalFacets`](#hierarchicalfacets) attribute.

The key is the name of the facet, and the `FacetLis`t` contains all filters selected for the associated facet name. The `FacetList` values are structured as a string that contain the values for each level separated by the configured separator.

When querying Algolia, the values stored in this attribute will be translated into the `facetFilters` attribute

### numericRefinements

`numericRefinements - { string: SearchParameters.OperatorList }`

This attribute contains all the filters that need to be applied on the numeric attributes.

The key is the name of the attribute, and the value is the filters to apply to this attribute.

When querying Algolia, the values stored in this attribute will be translated into the `numericFilters` attribute.

### tagRefinements

`tagRefinements - string[]`

This attribute contains all the tags used to refine the query.

When querying Algolia, the values stored in this attribute will be translated into the `tagFilters` attribute.


## Methods

### addDisjunctiveFacet

`addDisjunctiveFacet ( facet ) ⇒ SearchParameters`

Add a disjunctive facet to the disjunctiveFacets attribute of the helper configuration, if it isn't already present.

#### Parameter

Parameter | Type | Description
-|-|-
`facet`|`string`|Disjunctive facet name to add

#### Returns

[`SearchParameters`](#searchparameters)

### addDisjunctiveFacetRefinement

`addDisjunctiveFacetRefinement ( facet, value ) ⇒ SearchParameters`

![chainable](images/buttons/chainable.svg) [![event:change](images/buttons/event_change.svg)](#eventchange)

Add a disjunctive facet to the disjunctiveFacets attribute of the Helper configuration, if it isn't already present.

#### Parameters

Parameter | Type | Description
-|-|-
`facet`|`string`|Attribute to apply the faceting on
`value`|`string`|Value of the attribute (will be converted to string)

#### Returns

[`SearchParameters`](#searchparameters)

### addExcludeRefinement

`addExcludeRefinement ( facetvalue ) ⇒ SearchParameters`

Exclude a value from a standard facet.

#### Parameters

Parameter | Type | Description
-|-|-
`facet`|`string`|Attribute to apply the exclusion on
`value`|`string`|Value of the attribute (will be converted to string)

#### Returns

[`SearchParameters`](#searchparameters)

## addFacet


 {{> jsdoc jsdoc/state/addFacetRefinement}} {{> jsdoc jsdoc/state/addHierarchicalFacet}} {{> jsdoc jsdoc/state/addHierarchicalFacetRefinement}} {{> jsdoc jsdoc/state/addNumericRefinement}} {{> jsdoc jsdoc/state/addTagRefinement}} {{> jsdoc jsdoc/state/clearRefinements}} {{> jsdoc jsdoc/state/clearTags}} {{> jsdoc jsdoc/state/getConjunctiveRefinements}} {{> jsdoc jsdoc/state/getDisjunctiveRefinements}} {{> jsdoc jsdoc/state/getExcludeRefinements}} {{> jsdoc jsdoc/state/getHierarchicalFacetBreadcrumb}} {{> jsdoc jsdoc/state/getHierarchicalFacetByName}} {{> jsdoc jsdoc/state/getHierarchicalRefinement}} {{> jsdoc jsdoc/state/getNumericRefinements}} {{> jsdoc jsdoc/state/getNumericRefinement}} {{> jsdoc jsdoc/state/getRefinedDisjunctiveFacets}} {{> jsdoc jsdoc/state/getRefinedHierarchicalFacets}} {{> jsdoc jsdoc/state/getUnrefinedDisjunctiveFacets}} {{> jsdoc jsdoc/state/isConjunctiveFacet}} {{> jsdoc jsdoc/state/isDisjunctiveFacetRefined}} {{> jsdoc jsdoc/state/isDisjunctiveFacet}} {{> jsdoc jsdoc/state/isExcludeRefined}} {{> jsdoc jsdoc/state/isFacetRefined}} {{> jsdoc jsdoc/state/isHierarchicalFacetRefined}} {{> jsdoc jsdoc/state/isHierarchicalFacet}} {{> jsdoc jsdoc/state/isNumericRefined}} {{> jsdoc jsdoc/state/isTagRefined}} {{> jsdoc jsdoc/state/make}} {{> jsdoc jsdoc/state/removeExcludeRefinement}} {{> jsdoc jsdoc/state/removeFacet}} {{> jsdoc jsdoc/state/removeFacetRefinement}} {{> jsdoc jsdoc/state/removeDisjunctiveFacet}} {{> jsdoc jsdoc/state/removeDisjunctiveFacetRefinement}} {{> jsdoc jsdoc/state/removeHierarchicalFacet}} {{> jsdoc jsdoc/state/removeHierarchicalFacetRefinement}} {{> jsdoc jsdoc/state/removeTagRefinement}} {{> jsdoc jsdoc/state/setDisjunctiveFacets}} {{> jsdoc jsdoc/state/setFacets}} {{> jsdoc jsdoc/state/setHitsPerPage}} {{> jsdoc jsdoc/state/setPage}} {{> jsdoc jsdoc/state/setQueryParameters}} {{> jsdoc jsdoc/state/setQueryParameter}} {{> jsdoc jsdoc/state/setQuery}} {{> jsdoc jsdoc/state/setTypoTolerance}} {{> jsdoc jsdoc/state/toggleDisjunctiveFacetRefinement}} {{> jsdoc jsdoc/state/toggleExcludeFacetRefinement}} {{> jsdoc jsdoc/state/toggleConjunctiveFacetRefinement}} {{> jsdoc jsdoc/state/toggleHierarchicalFacetRefinement}} {{> jsdoc jsdoc/state/toggleFacetRefinement}} {{> jsdoc jsdoc/state/toggleTagRefinement}} {{> jsdoc jsdoc/state/validate}}


