### 1. Usage collection
CloudStack uses time based metering for its resource usage, which means always having percentage usage over specified window.

### 2. Internal scheduler
**API**: /scheduler/{command} <br/>
**URL** `http://IP_Addr:PORT/{context_name}/scheduler/{command}` <br/>
**Commands**: force, status, start, stop, restart <br/>
**Type**: Get <br/>
**Headers**:  None (OAuth will be integrated in future release)<br/>
**Parameters** : None <br/>
**Response Code** : 200 <br/>
**Request** : None<br/>

### 3. Accessing UDR records and meterlist
CloudStack shares the same RESTful APIs as [OpenStack](https://github.com/icclab/cyclops-udr/wiki/OpenStack)