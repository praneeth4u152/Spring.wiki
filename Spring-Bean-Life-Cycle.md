https://examples.javacodegeeks.com/wp-content/uploads/2019/01/project-spring-bean-lifecycle-flowchart-architecture-guide-img1.jpeg.webp

When Container start BeaFactory is responsible to instantiate the Bean and it requires to go some post initialization steps to be in usable state .
When Bean is no longer required Bean Factory is responsible to destroy the bean .

We have some call back methods to do operation during lifecycle of bean

Post Initialiazaton callback methods

Pre-Destruction callback methods