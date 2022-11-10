
# Algolia's JS helper is companion to Algolia's JS API client, used by instantsearch.js

It's a set of functions and patterns that make it possible to customize search experiences at a deeper level. Working side-by-side with the Algolia JS Client, the JS Helper exposes interfaces to perform advanced faceting, manage stateful parameters, and subscribe to events.

**[Get started](getting%20started.md)**

# Reusable abstractions

The Helper can be used in any context and helps structure your search logic. The Helper:

- Defines an immutable source of truth for search parameters
- Dispatches events at key stages of the search cycle.

**[Helper concepts](concepts.md)**

# Framework-agnostic

The Helper can be any search application's best friend. The architecture isn't tied to a specific framework nor does it leak any unsightly abstractions. And it's battle-tested—we use it inside of our widget-based, full-page search library [instantsearch.js](https://www.algolia.com/doc/guides/building-search-ui/what-is-instantsearch/js/).

**[Helper examples](examples.md)**
