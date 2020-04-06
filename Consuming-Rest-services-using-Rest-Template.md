Create a Rest template bean

using resttemplate we have to consume rest services

Rest Template getForObject or getForEntity methods to make an HTTP GET call. Both of these operations need a URL and the ResponseObject class.


3
4
5
6
7
8
9
10
11
12
13
14
15
16
17
18
19
20
21
22
23
24
25
26
27
28
29
30
31
32
33
34
35
36
37
38
39
40
41
42
43
44
45
46
47
48
49
50
51
52
53
54
55
56
57
58
59
 
@RestController
@RequestMapping("/")
public class ServiceController {
 
 @Autowired
 RestTemplate restTemplate;
 
 
 @Value("${operations.restURL}")
 String serviceURL;
 
 
 //Consuming a service by GET method
 @GetMapping("/availableOperations")
 String getAvailableOperations() {
 return restTemplate.getForObject(serviceURL, String.class);
 }
 
 /**
 Consuming a service by postForObject method, this method is exposed as a get operation if user doesn't
 post a request object we will create a new request and post it to the URL/service endpoint
 */
 @GetMapping("/availability")
 String getAvailability() {
 return restTemplate.postForObject(serviceURL, createAvailabilityRequest(), String.class);
 }
 
 /**
 Consuming a service by postForEntity method, this method is exposed as a post operation if user 
 post a request object(JSON) it will be automatically mapped to Request parameter.
 */
 @PostMapping("/availability")
 public String postAvailability(@RequestBody Availability availabilityRequest) {
 
 ResponseEntity<String> response = restTemplate.postForEntity(serviceURL, availabilityRequest,
 String.class);
 return response.getBody();
 }
 
 
 
 private Object createAvailabilityRequest() {
 AddOnAvailability addOnAvailability = new AddOnAvailability();
 addOnAvailability.setCheckInDate("09/14/2017");
 addOnAvailability.setCheckOutDate("09/16/2017");
 addOnAvailability.setItemCode("");
 addOnAvailability.setAddOnCategory("10");
 return addOnAvailability;
 } 
 
 @Bean
 public RestTemplate rest() {
 return new RestTemplate();
 }
 
}
 
