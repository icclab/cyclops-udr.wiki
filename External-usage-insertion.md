### External Data Insertion (PaaS/SaaS)

**API**: /ext/app<br/>
**URL** `http://IP_Addr:PORT/{context_name}/ext/app` <br/>
**Type** : Post <br/>
**Headers**:  None (OAuth will be integrated in future release)<br/>
**Parameters** : None <br/>
**Response Code** : 200

**Request**
 ```json
[
  {
    "source": "mysql",
    "usage": 10,
    "meterName": "database",
    "userId": "fname.lname",
    "timestamp": 1459236798
  }
]
```

**Response**
```json
{
    "timestamp": "2015-01-19T14:17:04.588+01:00",
    "status": "Success",
    "message": "Data saved into the DB"
}
```

***
### Accessing UDR records and meterlist
PaaS and SaaS external data insertion shares the same RESTful APIs as [resource usage](https://github.com/icclab/cyclops-udr/wiki/OpenStack)