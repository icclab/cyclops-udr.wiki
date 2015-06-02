### 1. User Usage data
**API**: /usage <br/>
**URL** `http://IP_Addr:PORT/{context_name}/usage` <br/>
**Type**: Get <br/>
**Headers**:  None (OAuth will be integrated in future release)<br/>
**Parameters** : <br/>
userid : String<br/>
from : Date (Ex: 2015-01-12 01:10:00)<br/>
to : Date (Ex: 2015-01-13 09:30:00)<br/>
<br/>
**Response Code** : 200<br/>
**Request** : None<br/>

**Response**
 ```json
{
  "userid": "49588f5cea984040bc05d871eff67d2f",
  "time": {
    "to": "2015-01-12 01:10:00",
    "from": "2015-01-12 01:01:00"
  },
  "usage": {
    "openstack": [
      {
        "name": "network.incoming.bytes",
        "columns": [
          "time",
          "sum",
          "unit"
        ],
        "points": [
          [
            0,
            52200714,
            "B"
          ]
        ]
      },
      {
        "name": "cpu_util",
        "columns": [
          "time",
          "sequence_number",
          "avg",
          "unit"
        ],
        "points": [
          [
            1421024460734,
            124666640001,
            74.31932,
            "%"
          ],
          [
            1421024460734,
            124666550001,
            0.7899716,
            "%"
          ]
        ]
      }
    ]
  }
}
```
***
### 2. External Data Insertion (PaaS/SaaS)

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
***

### 3. Selected Meter List

**API**: /meters<br/>
**URL** `http://IP_Addr:PORT/{context_name}/meters` <br/>
**Type** : Post <br/>
**Headers**:  None (OAuth will be integrated in future release)<br/>
**Parameters** : None <br/>
**Response Code** : 200

 **Request**
```json
[
  {
    "name" : "meterselection",
    "columns" : ["time", "source", "metersource", "metertype", "metername", "status"],
    "points" : [
      [1425466343000, "cyclops-ui", "openstack", "gauge", "cpu_util", 1],
      [1425466343000, "cyclops-ui", "openstack", "cumulative", "network.incoming.bytes", 0]
    ]
  }
]
```
####Info
Status = 0 : Meter is not selected for usage metrics collection <br/>
Status = 1 : Meter is selected for usage metrics collection
Source : Application which has enabled/disabled the meter for usage data collection 

**Response**
```json
{
    "timestamp": "2015-01-19T14:17:04.588+01:00",
    "status": "Success",
    "message": "Data saved into the DB"
}
```
***