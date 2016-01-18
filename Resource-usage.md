# API reference guide
OpenStack and CloudStack resource usage

### 1. User Usage data record
**API**: /usage/users/{user_id} <br/>
**URL** `http://IP_Addr:PORT/{context_name}/usage/users/{user_id}` <br/>
**Type**: Get <br/>
**Headers**:  None (OAuth will be integrated in future release)<br/>
**Parameters** : <br/>
from : Date (Ex: 2015-01-12 01:10:00)<br/>
to : Date (Ex: 2015-01-13 09:30:00)<br/>
<br/>
**Response Code** : 200<br/>
**Request** : None<br/>

**Example Response**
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
**Troubleshooting**: if getting empty response make sure you have set up meterlist correctly

***
### 2. Resource Usage data record
**API**: /usage/resources/{resource_id} <br/>
**URL** `http://IP_Addr:PORT/{context_name}/usage/resources/{resource_id}` <br/>
**Type**: Get <br/>
**Headers**:  None (OAuth will be integrated in future release)<br/>
**Parameters** : <br/>
from : Date (Ex: 2015-01-12 01:10:00)<br/>
to : Date (Ex: 2015-01-13 09:30:00)<br/>
<br/>
**Response Code** : 200<br/>
**Request** : None<br/>

**Example Response**
 ```json
{
  "resourceid": "test.external.meter1",
  "time": {
    "to": "2015-06-07 10:19:46",
    "from": "2015-04-07 01:19:46"
  },
  "column": [
    "time",
    "sum",
    "userid"
  ],
  "usage": [
    [
      0,
      22148,
      "piyush"
    ],
[
      0,
      97348,
      "vinc"
    ]
  ]
}
```
***
### 3. External Data Insertion (PaaS/SaaS)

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

### 4. Update Meter List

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

### 5. Selected Meter List

**API**: /meters<br/>
**URL** `http://IP_Addr:PORT/{context_name}/meters` <br/>
**Type** : GET <br/>
**Headers**:  None (OAuth will be integrated in future release)<br/>
**Parameters** : None <br/>
**Response Code** : 200

 **Request** None

 **Response**
```json
{
    "name" : "meterselection",
    "columns" : ["time", "source", "metersource", "metertype", "metername", "status"],
    "points" : [
      [1425466343000, "cyclops-ui", "openstack", "gauge", "cpu_util", 1],
      [1425466343000, "cyclops-ui", "openstack", "cumulative", "network.incoming.bytes", 0]
    ]
 }
```
####Info
Status = 0 : Meter is not selected for usage metrics collection <br/>
Status = 1 : Meter is selected for usage metrics collection
Source : Application which has enabled/disabled the meter for usage data collection 
***

### 6. Reloading Usage collection manually
**For OpenStack**: /api <br/>
**For CloudStack**: /scheduler/{command} <br/>
**Commands**: force, status, start, stop, restart <br/>
**Type**: Get <br/>
**Headers**:  None (OAuth will be integrated in future release)<br/>
**Parameters** : None <br/>
**Response Code** : 200 <br/>
**Request** : None<br/>

***
### Components & Libraries Used
* <a href="https://www.sensuapp.org">Sensu</a>
* <a href="https://www.influxdb.com">InfluxDB</a>
* <a href="https://tomcat.apache.org">Tomcat7</a>
* <a href="https://httpd.apache.org">Apache2</a> 
* <a href="https://restlet.com">RESTLET</a> 