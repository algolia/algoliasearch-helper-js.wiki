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

The v1 was based on callback and it looked like that :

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

The newest relies on events to give the results back. There are now two events
for the results "result" and "error" :

```javascript
var client = algoliasearch( "app_id", "secret" );
var helper = algoliasearchHelper( client, "myMainIndex" );

helper.on( "result", function( result ) {
  //using the result
} );

helper.on( "error", function( err ) {
  //error handling
} );
```

## Make a query

The v2 propose a chainable API to set the state of the search. Also no setters
will ever trigger a search by itself.

```javascript
helper.setQuery( $q.val() )
      .setPage( 0 )
      .search();
```
