Singleton : only one instance per spring IOC container

Prototype :  provides new instance on call of specific Bean from IOC container

Request : Bean is valid for one particular request

Session : Bean is valid for one particular session i.e., user login

IOC container : ApplicationContext is considered as IOC container in Spring and is responsible to create,configure and manage beans . IOC container get information to of what beans to create from configuration metadat using either xml/annotations .
It uses DI to wire the objects into spring application .
IOC containers:
      Bean Factory
      ApplicationContext

Dependency Injection  : All dependencies of a Object gets loaded automatically into a Object using Spring . We have to inform Spring IOC container what all are the dependent Objects to be loaded when a bean is instantiated . 

@Autowire : Wires the dependent Object into a class which are already created .

@Required : This annotation to be mentioned on top of the class to be mentioned if there are multiple beans f same type. If there are 2 Objects implementing a interface and @Autowire will decide to which bean it should be loaded based on this annotation

@qualifier : This is used to resolve conflicts if multiple beans of sme type are used for DI using @Autowire.

@Component,@Bean,@Service : Specifies Spring that it should be treated as a bean to be inialized by IOC container .

@Scope : Defines scope of the bean , to be mentione on top of the class .