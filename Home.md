# Spring-MVC-REST


Technical Task - Java Spring MVC

Building WIFI reputation tracking system. 
This system will aggregate connected clients report on the security and bandwidth of the network. 
Later, the analyzed data can be served as suggestion, of various network statuses, in client’s area.
   
Build backend RESTful API for network reporting and fetching.


1.
	a.	Wifi Network
		{
			"id" : "123456",
			"auth": <can be either 'wpa' or 'public'>,
			"avg_throughput": <a float of average bandwidth in mbit/sec >
			"devices":[{"id":"a1b2"},{"id":"c3d4"}]
		}

	b.	API  
		i. fetch network by id 
		Request: 
		GET http://my-service/api/network?id=123456
	
		Response: 
		JSON of wifi network

		ii. connect device to network (if no such network exists, create new one)
		Request: 
		PUT http://my-service/api/network/connect
		{
			"device_id": "a1b2",
			"network_id": "123456",
			"auth" : "wpa"
		}

		iii. report network throughput (if no such network exists, create new one)
		Request: 
		POST http://my-service/api/network/report
		{
			"device_id": "a1b2",
			"network_id": "6",
			"throughput" : 500
		}
		Response: 
		ok/error


2.	Maybe:
	------
	Simple UI for model updating

3. 	Implementation Guidelines:
	--------------------------
	a. Choosing Java Spring
	b. Network and devices are mapped ONE-TO-MANY
	c. Each device report affects the avg_throuput of connected network
	d. Throughput=0 upon connection to network

