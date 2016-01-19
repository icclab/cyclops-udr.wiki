### 1. Usage collection
CloudStack provides time based metering, which means always using percentage values over a specified window. Except for this, our CloudStack integration has the same RESTful APIs as [OpenStack](https://github.com/icclab/cyclops-udr/wiki/OpenStack).

### 2. Internal scheduler
**API**: /scheduler/{command} <br/>
**URL** `http://IP_Addr:PORT/{context_name}/scheduler/{command}` <br/>
**Commands**: start, stop, status, force, restart <br/>
**Type**: Get <br/>
**Headers**:  None (OAuth will be integrated in future release)<br/>
**Parameters** : None <br/>
**Response Code** : 200 <br/>
**Request** : None<br/>