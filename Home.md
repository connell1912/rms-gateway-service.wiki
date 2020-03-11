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