This repository is a monolith containing the platform itself.
It is basically a PHP application backed by a PostgreSQL database + Redis/Node.js code to power the realtime services.
It also provides a routing service with [OSRM](http://project-osrm.org/).

![alt tag](https://raw.githubusercontent.com/coopcycle/coopcycle-web/master/docs/img/technical-overview.png)

### The HTTP API

At the core of the platform, there is an HTTP API, powered by PHP7 & [API Platform](https://api-platform.com/). 

It is used by the apps for pretty everything (view restaurants, place orders…)

[API documentation](https://coopcycle.org/api/docs)

### Authentication

Depending on the API endpoint, requests need to be authenticated with [JSON Web Token](https://en.wikipedia.org/wiki/JSON_Web_Token) (for example, placing an order). 

Also, each user in assigned a role. 

This allows different levels of access rights towards the API (for example, customers may not be able to list orders).

### The WebSocket API

To power the dispatch & tracking services, the platform provides WebSocket endpoints, powered by Node.js and/or [socket.io](https://socket.io/). 



### The routing engine

The platform needs to determine quite often which is the best route to take by bike. To avoid reaching Google Directions API quotas, the platform runs its own routing engine. 

It runs an [OSRM](http://project-osrm.org/) server which can be used by the website or the apps. 

### Payment

To pay by credit card, the platform uses [Stripe](https://stripe.com)

