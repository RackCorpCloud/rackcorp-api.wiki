Welcome to the rackcorp-api wiki!

# Description
This document describes the basic use of Rackcorp REST API. In the next topics we will explain how our REST API works, how to implement in your code, and other important information.

# **API latest version: v2.8**

## Basic access URL
Most commands of the api functions require you to have an APIUUID key. Any customer can generate this key through our portal - see below the menu path in the portal to generate the key. Also, you can generate as many keys you need, and restrict the access for each key.

path: ADMINISTRATION -> API -> ADD

base API url production: https://api.rackcorp.net/api/v2.8/

version: preferably the latest production version available

**Import: to use REST API standard format, the API Key must have the permissions addressed to the key. Otherwise, the standard response 'Access Denied' will be displayed.**

## Using Rackcorp REST API
Our APIs follow the REST standards, it means that you can easily implement procedures in your system using Rackcorp API and improve the integration with your resources.

## PATHS
As defined in REST standards, any object available through the API is called by the name in the path URL. 
> All calls must use lower case words in the URL and in the json data object passed through the request

### Example:
If you want to get the information of all Datacenters (DC) you call https://api.rackcorp.net/api/v2.8/dcs

This call will execute method **GET** and returns all DCs available in Rackcorp's Global Network

Response:
```js

{
  "matches": 35,
  "code": "OK",
  "message": "Datacentres Retrieved Successfully",
  "data": [
    {
      "dcid": "71",
      "dccode": "VOCUSIX-PER1",
      "dcname": "VOCUSIX-PER1",
      "dcdescription": "Australia, Perth (Vocus PerthIX)",
      "dccountrycode": "AU",
      "dccountryname": "Australia"
    },
    {
      "dcid": "67",
      "dccode": "VOCUS530-MEL1",
      "dcname": "VOCUS530-MEL1",
      "dcdescription": "Australia, Melbourne (Vocus 530 Collins)",
      "dccountrycode": "AU",
      "dccountryname": "Australia"
    },
    {
      "dcid": "75",
      "dccode": "RC-ZA-CLOUD1",
      "dcname": "RC-ZA-CLOUD1",
      "dcdescription": "South Africa DC1",
      "dccountrycode": "SA",
      "dccountryname": "South Africa"
    },
    {
      "dcid": "1",
      "dccode": "RC-US-TPH1",
      "dcname": "RC-US-TPH1",
      "dcdescription": "United States, Houston TX",
      "dccountrycode": "US",
      "dccountryname": "United States of America"
    },...
  ]
}

```

### Another Example:
If you want to view one specific DC, you call https://api.rackcorp.net/api/v2.8/dcs/1

Where:
* path API: https://api.rackcorp.net/api/v2.8/
* table: dcs
* id: 1

This call will execute method **GET** and specify the dcid=1 and return only the available record with dcid=1

Response:
```js

{
  "code": "OK",
  "message": "Datacentre Retrieved Successfully",
  "data": {
    "dcid": "1",
    "dccode": "RC-US-TPH1",
    "dcname": "RC-US-TPH1",
    "dcdescription": "United States, Houston TX",
    "dccountrycode": "US",
    "dccountryname": "United States of America"
  }
}

```

The calls described above are the standard for REST API calls. We will explain more about each method in the next topic

*****obs: all responses will return the response encapsulated into the variable "data"**

## ERRORS
We defined some standard errors which you can handle in our code

### Access Denied
This error inform that your key is not authorized to access the resource that you tried to reach

response:
`http status: 403`

json text:
```js

{
  "code": "ACCESS_DENIED",
  "message": "Access Denied"
}

```

### Fault
this error is related to a wrong request with wrong variables

response:
`http status: 200`

json text:
```js

{
  "code": "FAULT",
  "message": "Some text error message"
}

```

### OK
This response returns when the call was successfully processed. It can returns an object for a single response or an array for multiple objects

response:
`http status: 200`

json text object:
```js

{
  "code": "OK",
  "message": "Some text message",
  "data": {
  }
} 

```

json text array:
```js

{
  "code": "OK",
  "message": "Some text message",
  "data": [{
  }]
} 

```


## RESOURCES
Below you can check the resources and objects available to be called through our API. We are working to add more and more resources which you can call using REST API. Keep reading our wiki and following us to keep updated.

| table / object  | REST | Description | METHODS |
| ------------- | ------------- | ------------- | ------------- |
| API User  | apiusers  | the api keys available for the customer | **GET,PUT,POST,DELETE** |
| Billing Currencies  | billing/currencies  | List of active currencies which Rackcorp accept | **GET** |
| Billing Quotes  | billing/quote  | List of quotations by customer | **GET** |
| Billing Validate Promocode  | billing/promocode/validate  | function to validate the promocode | **GET** |
| Billing Promocodes  | billing/promocode  | list of promocodes by customer, create new campaign and update campaign | **GET, POST, PUT** |
| Billing Promocodes Campaign | billing/service/promo  | list of promocodes campaign by customer | **GET** |
| Billing Promocodes Types | billing/promo/types  | list of promocodes types | **GET** |
| Customer  | customers  | customers records | **GET, POST, PUT** |
| Customer Reseller | customers/reseller  | create customers as reseller | **POST** |
| Customer Signup | customers/signup | customer signup in Rackcorp portal | **POST** |
| Datacenter  | dcs  | datacenter available in Rackcorp Global Network | **GET** |
| DNS Domain | dns/domain  | the domains related to the customer | **GET,PUT,POST,DELETE** |
| DNS Records  | dns/records  | the records of DNS related to a domain | **GET,PUT,POST,DELETE** |
| DNS Region  | dns/region  | the regions applied for the DNS | **GET** |
| DNS Validation  | dns/validatedomainname  | function to validate the domain name  | **GET** |
| Device  | devices  | devices available in rackcorp network | **GET** |
| Email | emails | list emails, create and update emails box | **GET, POST, PUT** |
| Email Password | emails/updatepassword | Update the password for emails | **POST** |
| NIC  | device/nic  | Network Interfaces by devices available in rackcorp network | **GET** |
| IP  | device/ips  | IPs which belongs to Network Interfaces by devices available in rackcorp network | **GET, PUT, POST, DELETE** |
| Load Balancer | loadbalancers | List the CDN load balancers by customer |  **GET** |
| Order Create | order/create/server | Create new order to deploy new VM's | **POST** |
| Order Confirm | order/confirm/server | Confirm  and deploy new VM's | **GET** |
| Products Tags | products/tags | List all tags for products in Rackcorp | **GET** |
| Products Pricing | products/pricing |  List the price of Rackcorp products based on Customer | **GET**|
| Products VM's OS | products/os | List of OS offered by Rackcorp to deploy in VM's | **GET** |
| Products Unit | products/unit | List of the unit for each service if applicable | **GET** |
| RC Transactions  | rctransactions  | transactions executed in rackcorp VM and network by device | **GET** |
| Virtual LAN | vlans | the VLANs related by customers | **GET,PUT,POST,DELETE** |
| Virtual LAN IP | ipnetwork | the IP's by VLAN related by customer | **GET** |
| Storage SFTP | storagesftp | List storage sftp by customer, create and update sftp settings | **GET, POST, PUT, DELETE** |
| Storage SFTP Regions | storagesftpregions | List storage sftp regions | **GET** |
| Storage SFTP Users | storagesftpusers | List storage sftp users by customer | **GET, POST, PUT, DELETE** |
| Tickets | tickets | List tickets by customer | **GET, POST, PUT** |
| User | user | create a new user for a customer | **POST** |


## METHODS:
We allow to connect through our API using **GET, PUT, POST, DELETE** methods

We put all details of each resource with types, instructions how to use, and more in API tool called swagger. Please check this tool to learn more how to use our API in <a target="_black" href="https://app.swaggerhub.com/apis/RackCorp/Rackcorp-REST-API/2.8">Rackcorp Swagger REST API</a>

### Errors
If you call a resource which doesn't exist you will get the response below :
```js

{
    "code": "FAULT",
    "message": "Unknown command"
}

```

### **GET**
This method is used to GET all records or one specific record. You must inform the table/object that you want to get information and specify the `id` if you want to view only one record. Some tables/object you will be able to search with different conditionals. In this case you must use query string.

* For example:
> https://api.rackcorp.net/api/v2.8/customers?companyname=RackCorp Development Team

In this query, we are trying to search all customers with companyname = RackCorp Development Team

### **PUT**
This method is used to update any record. It uses a combination of url path with content json object in the request. 

* For example:
Change the API Key status from ACTIVE to INACTIVE 
> https://api.rackcorp.net/api/v2.8/apiusers/1

data request:
```js

{
  "data": {
    "customerid": 1,
    "status": "INACTIVE"
  }
}

```

### **POST**
This method is used to insert a new record in the table. It requires a content object to send the data

* For example:
Create a new API Key 
> https://api.rackcorp.net/api/v2.8/apiusers

```js

{
  "data": {
    "name": "My API Key Test",
    "secret": "mytest@1234",
    "customerid": 1,
    "status": "ACTIVE"
  }
}

```

### **DELETE**
This method delete the record. You must inform the table/object that you wanna get information and specify the `id` if you wanna delete.

* For example:
Delete an API Key 
> https://api.rackcorp.net/api/v2.8/apiusers/1

obs: you don't send any content for DELETE method. In some functions you need to send query some extra data in query string in the URL






