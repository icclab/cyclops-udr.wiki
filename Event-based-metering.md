### Message format

Event based metering expects RabbitMQ events to be in the following JSON structure:

```json
{
   "service_type": "your_service",
   "tenant_id": "user_id",
   "instance_id": "his_instance",
   "status": "start"
}
```

### Customisation
As it can be seen in the example above, you can easily supplement fields with your own semantics and UDR microservice will automatically track those events for you.

You only need to respect **start**/**stop** status, everything else will be propagated automatically.

***
### Accessing UDR records and meterlist
PaaS and SaaS external data insertion shares the same RESTful APIs as [resource consumption](https://github.com/icclab/cyclops-udr/wiki/Resource-consumption)