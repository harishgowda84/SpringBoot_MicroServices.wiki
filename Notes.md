
Monolithic architecture is a big container where all software components of an application are assembled together and tightly packaged

Let's take a example of E-commerce application
    Customer Service
    Product Service
	Cart Service
	Payment Service
	
Large and complex application
Slow development
    Difficult to understand and maintenance
	Code base is large
Blocks continuous development
Unscalable: Each component cannot be scaled individually
Unreliable: Any bug can bring down the entire application.
Inflexible: Difficult to adopt to new technologies.




	
It is an architectural style that structures an application as collection of small autonomous services,
modelled around a business domain.

Each microservice is responsible for it's own data model.

Decompose service based on business capability
Database per service pattern.


SOA:

  uses enterprise service bus for communication
  have shared data storage
  supports multiple message protocols
  
Microservice:

  Simple messaging systems.
  independent data storage.
  use lightweight protocols for communications.
  
  
Microservice design patterns:

Decomposition patterns
   deocmpose service around business capability
   
Integration patterns
   API Gateway pattern
   Aggregator pattern
   
Database Patterns
   Database per service.
   shared database per service.
 
Observability patterns
      health check
	  Log aggregation
	  
Cross cutting patterns
   Service discovery pattern
   Circuit breaker pattern
   Blue Green deployment pattern
   
   


  
  
