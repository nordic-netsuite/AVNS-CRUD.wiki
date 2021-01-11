## Parameters for POST call:
https://YOUR-INSTANCE-ID.netsuite.com/app/site/hosting/restlet.nl?script=X&deploy=Y
where 
YOUR-INSTANCE-ID = can be seen in the adressbar when logged into your envionment
script X= AVNSCRUD script id in Netsuite
deploy Y= deployment id in Netsuite 
The http url can be found in Netsuite under deployment of AVNSCRUD.

***

## Parameters for Header
Following parameters must be provided in Header:

| Parameter       | Comment |
|--------------   |---------|
| Consumer Key    | From Netsuite OAuth 1.0 configuration        |
| Consumer Secret | From Netsuite configuration |
| Token Key | From Netsuite configuration |
| Token Secret | From Netsuite configuration |
| Signature Method | HMAC-SHAI |
| Realm | Netsuite Account ID |
| Content/Type | application/json |	
| Host | Depends on netsuite server (see your instance adress) |
	

***

	
## Parameters for body	
| Parameter       | Comment |
|--------------   |---------|
| action | _Mandatory_<br>One of:<br>1. create: a record will be created in netsuite<br>2. read: a record will be returned from netsuite.<br>3. update: a record will be updated in netsuite<br>4. delete: a record will be deleted in netsuite<br>5.upsert: a record will be updated (if it exists) or created in netsuite |
| recordtype | _Mandatory_<br>Record type.<br>Any custom or netsuite standard record type. Standard records can be found in [NetSuite Record Browser](https://www.netsuite.com/help/helpcenter/en_US/srbrowser/Browser2016_1/schema/record/account.html?mode=package).|
| customform | _Optional_<br>internal id of the custom form to use in a “create” action |
| returntype | One of:<br>1. record: a whole record is returned as a JSON structure<br>2. id: the id of the record is returned<br>3. externalid: the externalid of the record is returned |
| id | Mandatory for “update”, “delete” and “read” (if externalid not provided) internal id of the record to update/delete/read |
| externalid | Optional for “update”, “delete” and “read”<br>Mandatory for “upsert”<br>external id of the record to update/delete/read/upsert |
| fields | Mandatory for “create”, “update” and “upsert”<br>fields:[{name:"field internal id",value:"field value",text:true/false},{...} ]<br>text parameter may be omitted (default is false)<br>text=true (value is a text) – text=false (value is numeric)<br><br>Fields of type List/Record may be referred to **by externalid** as follows:<br>fields:[{name:"field internal id",src:”record internal id”, externalid:”externalid of referred record"},{...} ]<br><br>Fields of type List/Record may be referred to **by name** as follows:<br>fields:[{name:"field internal id",src:”record internal id”, namesrc:”name of referred record"},{...} ] |
| sublists | Optional parameter for “create” and “update”<br>JSON structure with sublist items<br>**sublists parameter in a “create” call:**<br>sublists:[id:"sublist internal id", rows:[{fields:[{name:"field internal id",value:"field value", text:true/false},{...}], {...}]]<br><br>Fields of type List/Record may be referred to **by external id** as follows:<br>sublists:[id:"sublist internal id", rows:[{fields:[{name:"field internal id",src:"record internal id",externalid:”externalid of referred record},{...}], {...}]]<br>Fields of type List/Record may be referred to **by name** as follows:<br>sublists:[id:"sublist internal id", rows:[{fields:[{name:"field internal id",src:"record internal id",namesrc:”name of referred record},{...}], {...}]]<br><br>**Sublists parameter in an “update” call:**<br>sublists:[id:"sublist internal id", rows:[{key: “field internal id”, keyvalue: “value of key”, fields:[{name:"field internal id",value:"field value",text:true/false},{...}], {...}]]<br>key: a field with unique values in sublist, used to identify which row to update<br>keyvalue: value of field in key<br><br>Fields of type List/Record may be referred to **by external id** as follows:<br>sublists:[id:"sublist internal id", rows:[{key: “field internal id”, keyvalue: “value of key”, fields:[{name:"field internal id",src:"record internal id",externalid:”externalid of referred record”},{...}], {...}]]<br><br>Fields of type List/Record may be referred to **by name** as follows:<br>sublists:[id:"sublist internal id", rows:[{key: “field internal id”, keyvalue: “value of key”, fields:[{name:"field internal id",src:"record internal id",namesrc:”name of referred record”},{...}], {...}]]|


***
## Restlet Answer
| Property       | Comment |
|status | One of:<br>“OK”: successful<br>“ERROR”: failure, the restlet call has failed to perform action|
| details|[]: if status “OK” otherwise<br>[{“code”: “error code”,<br>
  “detail”: “description of error”}]|
|id|Internal id of record created, read, updated or deleted|
|externalid|Extenal id of record created, read, updated or deleted|
|record|A JSON structure with the record created, read, updated or deleted|














