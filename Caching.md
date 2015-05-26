Please read about Spring Framework's [Cache Abstraction](http://docs.spring.io/spring/docs/current/spring-framework-reference/html/cache.html) first.

***

* What should get cached? All data that is written once and read multiple times. In ARSnova, there is an inherent 1:n relationship between teachers and students. This makes everything the teacher creates a candidate for caching. But there are more opportunities, like students' answers that are mostly written once and cannot be changed afterwards. Be aware though that in this case, once a new answer comes in, the cache has to be invalidated. With many students answering questions at the same time the effects of caching go away since the cache is invalidated all the time.
* Use `CacheBuster` to clear cache entries based on events
* `@Cacheable`, `@CachePut`, `@CacheEvict`, `@Caching`
* Caching requires use of Spring Proxies: methods invoked using `this` ignore all caching annotations. They only work across object boundaries because Spring is only able to intercept calls if they are going through a Spring Proxy. This could only be solved using AOP, but we have no intention to support this in the near future.
  * Exception: Since the `databaseDao` bean needs to call several methods on the same object, we implemented a workaround that allows access to the bean's proxy. When `getDatabaseDao()` is called within the bean, the proxy is returned that should be used instead of `this`.
* Design for caching: Use domain objects, provide `equals`/`hashCode` methods, make it easy to update or delete cache entries
  * Bad: `public ResultObject notVeryCacheable(String sessionId, String questionVariant, String subject)` requires complex key construction using Spring Expression Language (SpEL): `@Cacheable(value = "notverycacheable", key = "#p0.concat('-').concat(#p1).concat('-').concat(#p2)")`
  * Good: `public ResultObject veryCacheable(Session session)` can be cached with `@Cacheable("verycacheable")`
* Do not rely on the cache's existence: Keep expensive calls to a minimum, i.e., do not hit the database multiple times even though you think further calls are served by the cache.

# List of cache entries and associated keys

Here is a list of all caches, their keys, and a short description.

## Question

* Cache name: `skillquestions`, key: `Session` entity -- Contains all questions for the specified session irrespective of their variant.
* `lecturequestions`, `Session` entity
* `preparationquestions`, `Session` entity
* `flashcarquestions`, `Session` entity
* `questions`, `Question` entity -- Contains single question objects

## Session

* `sessions`, keyword of session -- Contains sessions identified by their keywords.
* `sessions`, database id of session -- Although it shares the name of the previously mentioned cache, it is in essence a different cache because the keys are different. This means that the same `Session` object might be associated with two different keys.