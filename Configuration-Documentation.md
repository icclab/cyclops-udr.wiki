### Configuration variables documentation

**Configuration variables**

Environment Variable                     *(Common in all use-cases)*
```env
Environment=Openstack                    #This will change depending on the use-case (Openstack, Cloudstack or Events are the currently available options. In new versions this is going to be unified)
```

Database variables                       *(Common in all use-cases)*
```influxdb
InfluxDBURL=http://localhost:8086        #InfluxDB ip address and port
InfluxDBUsername=root                    #InfluxDB username
InfluxDBPassword=root                    #InfluxDB password
InfluxDBDatabaseName=udr_service         #Name of the database where UDR are going to be stored
```
Scheduler parameters                     *(Common in all use-cases)*
```scheduler
ScheduleFrequency=600                    #Frequency (in seconds) for the UDR generation
```
Keystone credentials                     *(Openstack use-case Environment=Openstack)*
```credentials
KeystoneURL=http://openstack:5000/v2.0   #OpenStack Keystone endpoint
KeystoneUsername=admin                   #OpenStack Username with admin rights/permission to use ceilometer
KeystonePassword=pass                    #OpenStack Password
KeystoneTenantName=admin                 #Tenant name
CeilometerURL=http://openstack:8777/v2/  #OpenStack 
```

Event queue info and events database     *(Events Use-case Environment=Events)*
```events
RabbitMQUsername=guest                   #RabbitMQ username (Default:guest)
RabbitMQPassword=guest                   #RabbitMQ password (Default:guest)
RabbitMQHost=localhost                   #ip where the RabbitMQ is deployed
RabbitMQPort=5672                        #Port used to read the queues
RabbitMQVirtualHost=/                    #RabbitMQ Host

MCNDBEventsName=mcn_events               #Name of the database where Events are going to be stored
MCNEventStart=start                      #Keyword used to detect a start event
MCNEventQueue=mcnevents                  #Queue name where the Events are going to be read
```

CloudStack credentials and variables     *(Cloudstack use-case Environment=Cloudstack)*
```cloudstack
CloudStackURL=your_url                   #ip where CloudStack is deployed
CloudStackAPIKey=your_api                #Own API key
CloudStackSecretKey=your_secret          #Own Secret key
CloudStackFirstImport=2016-01-13         #First date to import data from
CloudStackPageSize=500                   #Page size of the imported data (used to store in db)
CloudStackDBLogsName=udr_logs            #Logs DB name
CloudStackEventMeasurement=events        #Name of the table where the events are going to be stored
CloudStackMeterListSelection=meterlist   #Name of the table where the meters list is going to be stored
```