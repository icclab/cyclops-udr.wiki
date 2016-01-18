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

You only need to respect **start/stop**, everything else will be calculated and propagated by UDR automatically.

***
### Accessing UDR records and meterlist
Event based metering shares the same RESTful APIs as [resource consumption](https://github.com/icclab/cyclops-udr/wiki/Resource-consumption)