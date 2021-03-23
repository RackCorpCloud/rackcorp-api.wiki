Welcome to the rackcorp-api wiki!

# Description
This document describes the basic use and applicability of Rackcorp REST API. In the next topics we will explain how our REST API works, how to implement in your code, and other important information.

# **API latest version: v2.5**

## Basic access URL
The access to the api depends on APIUUID key. Any customer can generate this key through our portal, below you can check the path in portal to generate the key. Also, you can generate as many keys you need, and restrict the access for each key.

path: ADMINISTRATION -> API -> ADD

base API url: https://api.rackcorp.net/api/v2.5
version: preferenciable the last version available

## Using Rackcorp REST API
Our procedure to use our APIs follow the REST standard, it means that you can easily implement the calls and get the responses in a format that will fit in any code.

## PATHS
As defined in REST standards any object available through the API is called by the name. 
> All calls must use lower case words in the URL and in the json data passed through the objects

### Example:
If you wanna get the information of Datacenter (DC) you call https://api.rackcorp.net/api/v2.5/dcs

This call will execute method **GET** and return all DC available in Rackcorp Global Network

### Another Example:
If you wanna get one specific DC you call https://api.rackcorp.net/api/v2.5/dcs/1

This call will execute method **GET** and specify the dcid=1 and return only the available record with dcid=1

The calls described above are the standard for REST API calls. We will explain more about each method in the next topic

## METHODS:
We allow to connect through our API using **GET, PUT, POST, DELETE** methods

### **GET**
This method is used to GET all records or one specific record. You must inform the table/object that you wanna get information and specify the id if you wanna get only one record. Some tables/object you will be able to search with different conditionals. In this case you must use query string.

* For example:
> https://api.rackcorp.net/api/v2.5/customers?firtname=otto

In this query we are trying to search all customers with firstname = otto







