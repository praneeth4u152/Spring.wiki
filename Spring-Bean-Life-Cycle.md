https://examples.javacodegeeks.com/wp-content/uploads/2019/01/project-spring-bean-lifecycle-flowchart-architecture-guide-img1.jpeg.webp

When Container start BeaFactory is responsible to instantiate the Bean and it requires to go some post initialization steps to be in usable state .
When Bean is no longer required Bean Factory is responsible to destroy the bean .

We have some call back methods to do operation during lifecycle of bean

Post Initialiazaton callback methods

Pre-Destruction callback methods

Spring framework provides following 4 ways for controlling life cycle events of a bean:

InitializingBean and DisposableBean callback interfaces : Implement these interfaces in bean class

-->InitializationBean.Java has void afterPropertiesSet() throws Exception; method to implement post intitiala=ization

--> DisposableBean.java has void destroy() throws Exception; method to implement pre destroying 


*Aware interfaces for specific behavior

public class DemoBean implements ApplicationContextAware,
        ApplicationEventPublisherAware, BeanClassLoaderAware, BeanFactoryAware,
        BeanNameAware, LoadTimeWeaverAware, MessageSourceAware,
        NotificationPublisherAware, ResourceLoaderAware
{
    @Override
    public void setResourceLoader(ResourceLoader arg0) {
        // TODO Auto-generated method stub
    }
 
    @Override
    public void setNotificationPublisher(NotificationPublisher arg0) {
        // TODO Auto-generated method stub
 
    }
 
    @Override
    public void setMessageSource(MessageSource arg0) {
        // TODO Auto-generated method stub
    }
 
    @Override
    public void setLoadTimeWeaver(LoadTimeWeaver arg0) {
        // TODO Auto-generated method stub
    }
 
    @Override
    public void setBeanName(String arg0) {
        // TODO Auto-generated method stub
    }
 
    @Override
    public void setBeanFactory(BeanFactory arg0) throws BeansException {
        // TODO Auto-generated method stub
    }
 
    @Override
    public void setBeanClassLoader(ClassLoader arg0) {
        // TODO Auto-generated method stub
    }
 
    @Override
    public void setApplicationEventPublisher(ApplicationEventPublisher arg0) {
        // TODO Auto-generated method stub
    }
 
    @Override
    public void setApplicationContext(ApplicationContext arg0)
            throws BeansException {
        // TODO Auto-generated method stub
    }
}

Custom init() and destroy() methods in bean configuration file : If we use xml confguration is used include init-method and destroy-method in bean definition

@PostConstruct and @PreDestroy annotations 

Methods annotated with above annotation are called when bean is initialized and destroyed