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
    "metadata": {
      "source": "mysql"
    },
    "usage": [
      {
        "usage": 3,
        "metername": "database",
        "userid": "fName.lName",
        "timestamp": 1421673128
      }
    ]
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

**Note**: external data insertion can be used both with OpenStack and CloudStack UDR

***
### Accessing UDR records and meterlist
PaaS and SaaS external data insertion shares the same RESTful APIs as [resource consumption](https://github.com/icclab/cyclops-udr/wiki/Resource-consumption)