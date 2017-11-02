# Search

The search itself has undergone many different iterations since the first prototype was working. Currently, the search itself is powerd by [elasticlunr.js](http://elasticlunr.com). Elasticlunr is a JavaScript npm modules that was works great in both the frontend and the backend. For Search NEU it is being used in the backend. When the server first starts up, it loads the search index from a static file on the filesystem. This search index takes some time to build (5 seconds or so), but once built, can be used to search for anything very quickly. Under the hood, it uses a [Trie](https://en.wikipedia.org/wiki/Trie) to process the searches. 


# History

One of the first iterations 
