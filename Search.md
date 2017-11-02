# Search

The search itself has undergone many different iterations since the first prototype was working. Currently, the search itself is powerd by [elasticlunr.js](http://elasticlunr.com). Elasticlunr is a JavaScript npm modules that was works great in both the frontend and the backend. For Search NEU it is being used in the backend. When the server first starts up, it loads the search index from a static file on the filesystem. This search index takes some time to build (5 seconds or so), but once built, can be used to search for anything very quickly. Under the hood, it uses a [Trie](https://en.wikipedia.org/wiki/Trie) to process the searches. The search index and the data are all stored in RAM so which makes searches very fast. Each semester at NEU is about 7MB of data and a 7MB search index When a user types something into the search box, it is immediately sent to the server, where the search is processed. For every result, the 

When you are typing something into the box, it just loads the first 5 results.

to write about: mixing both classes and employees results into one results list, the scoring, all of the little optimizations

# History

One of the first iterations 
