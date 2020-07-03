# Wikidata maxLag related parameters

## Wikidata toolkit parameters

Wikidata suffers lag and may reject updates in cases the server are overloaded. The [Wikidata Toolkit](https://github.com/Wikidata/Wikidata-Toolkit) on which the ISSNBot is built offers some parameters to cope with this situation, and these parameters are exposed in the command line :

- `maxLag`: Sets the maxLag parameter on Wikidata connection in seconds. Defaults to 5. : "make the client wait until the replication lag is less than the specified value". See http://wikidata.github.io/Wikidata-Toolkit/org/wikidata/wdtk/wikibaseapi/WikibaseDataEditor.html#getMaxLag(). Current maxLag can be seen at https://www.wikidata.org/w/api.php?action=query&titles=MediaWiki&format=json&maxlag=-1
- `maxLagFirstWaitTime`: Sets the maxLagFirstWaitTime parameter on Wikidata connection in milliseconds. Defaults to 1000. See http://wikidata.github.io/Wikidata-Toolkit/org/wikidata/wdtk/wikibaseapi/WikibaseDataEditor.html#setMaxLagFirstWaitTime(int)
- `maxLagBackoffFactor`:Sets the maxLagBackoffFactor parameter on Wikidata connection. Defaults to 1.5. Multiplicator of wait time between each attempt. See http://wikidata.github.io/Wikidata-Toolkit/org/wikidata/wdtk/wikibaseapi/WikibaseDataEditor.html#setMaxLagBackOffFactor(double)
- `maxLagMaxRetries`: Sets the maxLagmaxRetries parameter on Wikidata connection. Defaults to 14. Number of retries when server is overloaded. See http://wikidata.github.io/Wikidata-Toolkit/org/wikidata/wdtk/wikibaseapi/WikibaseDataEditor.html#setMaxLagMaxRetries(int)

## Other ISSNBot behavior

In addition, ISSNBot adds the following parameter:
- `pauseBetweenEdits`:Ensures the bot waits a given number of milliseconds between each call to the API. Wikidata Java API ensures an _average_ time between edits, defaulting to 2000ms, but computed in a window of 9 edits, and calls may be rejected before that. Set this value lower than 2000. Defaults to 1000.
- And in addition, if a Wikidata API call fails after `maxLagMaxRetries` retries, the ISSNBot itself will attempt calling the API again, up to 5 times. This number is not configurable. If after 5 attempts the edit is not made, then the record is considered in error.  