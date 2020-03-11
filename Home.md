![Revature Logo](https://revature.com/wp-content/uploads/2017/12/revature-logo-600x219.png)
1. [What is RMS Gateway Service?](#What-is-RMS-Gateway-Service)
2. [How it works](#How-it-works)

# What is RMS Gateway Service
Since the project utilizes the Netflix microservice architecture, the gateway service uses the Netlflix Zuul. Zuul will serve as an entrance for all the requests to the backend of other services. The gateway enables monitoring, routing, and security. 

# How it works
![Zuul](https://cdn.discordapp.com/attachments/686602349652738048/687296061005496321/Zuul-1.png)

Zuul runs inbound filters then the requests will be turned into proxies. The response will then be returned after running outbound filters.

## Filters
The filters are where the logic occurs for the gateway. They have the ability to perform large range of actions.
* Inbound filters run before being routed to the origin. This filter can be used for authentication and routing.
* Endpoint Filters are used for returning static responses.
* Outbound Filters run after getting a hold of the response from the origin. This is used for adding custom headers, metrics, and decorating the response for the user.

There are two types of filters the synchronous and the asynchronous.

## See Others: 
* [RMS - Meta](https://github.com/connell1912/rms-meta/wiki)
* [RMS - UI](https://github.com/connell1912/rms-ui/wiki)
* [RMS - Discovery - Service](https://github.com/connell1912/rms-discovery-service/wiki)
* [RMS - Config - Service](https://github.com/connell1912/rms-config-service/wiki)
* [RMS - Mail - Service](https://github.com/connell1912/rms-mail-service/wiki)
* [RMS - Employee - Service](https://github.com/connell1912/rms-employee-service/wiki)
* [RMS - Batch - Service](https://github.com/connell1912/rms-batch-service/wiki)
* [RMS - Work - Order - Service](https://github.com/connell1912/rms-work-order-service/wiki)
* [RMS - Campus - Service](https://github.com/connell1912/rms-campus-service/wiki)