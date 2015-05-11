Please read about Spring Framework's [Cache Abstraction](http://docs.spring.io/spring/docs/current/spring-framework-reference/html/cache.html) first.

***

* `CacheBuster` to clear cache entries based on events
* `@Cacheable`, `@CachePut`, `@CacheEvict`, `@Caching`
* Caching requires use of Spring Proxies
* Design for caching: Use domain objects, provide `equals`/`hashCode` methods, make it easy to update or delete cache entries
  * Bad: `public ResultObject notVeryCacheable(String sessionId, String questionVariant, String subject)` requires complex key construction using Spring Expression Language (SpEL): `@Cacheable(value = "notverycacheable", key = "#p0.concat('-').concat(#p1).concat('-').concat(#p2)")`
  * Good: `public ResultObject veryCacheable(Session session)` can be cached with `@Cacheable("verycacheable")`
* Do not rely on the cache's existence: Keep expensive calls to a minimum, i.e., do not hit the database multiple times even though you think further calls are served by the cache.