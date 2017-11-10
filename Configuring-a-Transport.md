Nimbus was originally designed for Azure Service Bus, and the SDK also worked for Windows Service Bus.

As time went on, Microsoft dropped compatibility between the Azure SDK and Windows Service Bus.

As a result, we now allow pluggable transports for Nimbus to use a different underlying infrastructure. 

We currently offer:

* [Windows Service Bus](Windows-Service-Bus)  
* [Azure Service Bus](azure-service-bus-transport)  
* [Redis](redis-transport)  
* [In Memory](in-memory-transport)  

