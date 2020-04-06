Singleton pattern ensures one instance of a particular class of per class loader.

Spring Singleton is  “per container per bean”.i.e., if we have 2 instances of same class will result in providing 2 bean id's 
Singleton instance in Spring will be stored in a cache of such singleton beans, and all subsequent requests and references for that named bean will result in the cached object being returned.

https://www.javadevjournal.com/spring/spring-singleton-vs-singleton-pattern/