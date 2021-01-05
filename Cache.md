# Cache

ActiveORM cache working for a type of queries like:  attribute lazyloading generated query and regular query)

Before caching all queries have to pass through a query transformator that actually responsible for query modification and collection metadata for further caching.

Query metadata like, what tables and what attributes used in the query, collect for future determination of cache segment.

**Simple query workflow:**

![Test](http://www.plantuml.com/plantuml/proxy?src=https://raw.githubusercontent.com/wiki/G-Art/coretex_web_platform/cache_pyml.md&cache=no)

ActiveORM cache has 3 predefined cache segments.

Name                                    |       feature      |   description
----------------------------------------|--------------------|--------------------------
genericCacheSegment                     |                    | 
productsItemTypeFeaturedCacheSegment    |                    |
singleItemFeaturedCacheSegment          |                    |