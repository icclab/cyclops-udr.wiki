### External Data Insertion (PaaS/SaaS)

**URL** `http://localhost:8080/udr/ext/{app_name}`

**Type** : Post <br/>
**Headers**:  None <br/>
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
        "usage": 1234222,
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
***
