Install Redis server lo, once after installation start redis server and go to redis cli to chk data

Docker image for redis
-----------------------
λ: docker pull redis
λ: docker run -p 6379:6379 -d --name redis-cache       
   \-v /usr/configs:/usr/redis_config 
   \redis redis-server /usr/redis_config/redis.conf
λ: docker exec -it redis-cache /bin/bash
λ: redis-cli

CMD> redis-cli
127.0.0.1:3889>get name
"***"
127.0.0.1:3889>set name <***>

127.0.0.1:3889>del <***>
127.0.0.1:3889>Exists <***>

Download Spring boot project with redis starer dependecy <spring-boot-starter-data-redis>

Confogure Redis cache from application.properties
# Redis Config
spring.cache.type=redis
spring.redis.host=localhost
spring.redis.port=6379

@EnableCaching : Annotation  to enable caching on spring boot main class

@Cacheable: To put some data into redis cache

@Cacheable(value = "users", key = "#userId", unless = "#result.followers < 12000")
@RequestMapping(value = "/{userId}", method = RequestMethod.GET)
public User getUser(@PathVariable String userId) {
  LOG.info("Getting user with ID {}.", userId);
  return userRepository.findOne(Long.valueOf(userId));
}

@CachePut : Update cache value
@CachePut(value = "users", key = "#user.id")
@PutMapping("/update")
public User updatePersonByID(@RequestBody User user) {
  userRepository.save(user);
  return user;
}

@CacheEvict: Remove cache value 
@CacheEvict(value = "users", allEntries=true)
@DeleteMapping("/{id}")
public void deleteUserByID(@PathVariable Long id) {
  LOG.info("deleting person with id {}", id);
  userRepository.delete(id);
}

CHeck data in Redis data base

run this application as

cmd:>mvn spring-boot:run