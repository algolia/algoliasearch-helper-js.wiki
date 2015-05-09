# Initialization

## The configuration

The configuration is similar to V1 :

```javascript
var client = algoliasearch( "app_id", "secret" );

var helper = algoliasearchHelper( client, "myMainIndex", { 
  facets : [ "mainCharacterFirstName", "year" ],
  disjunctiveFacets : [ "director" ]
} );
```

The configuration is pretty much the same but all the parameters are specified by the
[SearchParameters](http://algolia.github.io/algoliasearch-helper-js/docs/SearchParameters.html).

## Getting the response

The v1 was based on callback. With the method search you would trigger the search,
and once the results were fetched, it would call the provided callback, providing
an error if applicable and the results otherwise. It looked like that :

```javascript
var client = algoliasearch( "app_id", "secret" );
var helper = algoliasearchHelper( client, "myMainIndex" );

helper.search( "query", function( err, result ){
  if( err ) {
    //error handling
    return;
  }
  else {
    //Let's use the result
  }
});
```

The newest version relies on events to give the results back. Two events
can be triggered depending on weither you received an errror : "result" and "error".

The transpition of the v1 example below looks like that :

```javascript
var client = algoliasearch( "app_id", "secret" );
var helper = algoliasearchHelper( client, "myMainIndex" );

helper.on( "result", function( result ) {
  //using the result
} );

helper.on( "error", function( err ) {
  //error handling
} );

// Change the query and then trigger the search
helper.setQuery( "query" ).search();
```

## Make a query

The v2 propose a chainable API to set the state of the search. Also no setters
will ever trigger a search by itself.

```javascript
helper.setQuery( $q.val() )
      .setPage( 0 )
      .search();
```

## Stateful API and consistency

The API of V2 is almost the same as the one from V1. There is notable change, though.
There is only one methode that will trigger a search to Algolia : search. The others
will change the state, which is an object attached on the state property of the helper.

```javacript
// We start we a new helper. The query is set to "" by default

// Now we set a value to it
helper.setQuery( "my query" );

// The search state has changed and the value for query is "my query"
helper.state.query === "my query"; // true

// NB : no search has been triggered yet
// Let's trigger it!
helper.search();

// Now the "result" event has been triggered and the result will eventually be
// handled by the event handler.
```

The complete documentation of methods of the helper is available in the
[jsdoc](http://algolia.github.io/algoliasearch-helper-js/docs/AlgoliaSearchHelper.html)
